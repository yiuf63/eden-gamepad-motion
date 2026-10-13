<!--
# SPDX-FileCopyrightText: Copyright 2026 Eden Emulator Project
# SPDX-License-Identifier: GPL-3.0-or-later
-->

# Android gamepad motion (controller IMU) support

> **This is a personal, unofficial fork.** It is not affiliated with, reviewed by, or
> endorsed by the Eden Emulator project. It exists to solve two specific problems
> described below. Everything here is subject to change and may be wrong on hardware
> other than the one it was developed against.

This branch adds the ability to use a **physical controller's own IMU** (gyroscope and
accelerometer) for motion input on Android, and fixes a crash that made the game exit
when opening the Controls page from the in-game side menu.

It was written against upstream `218c6705d9` and consists of changes to the Android
frontend plus a small settings addition. No core emulation code is modified.

---

## 1. What was broken

### 1.1 Gamepad motion axes were transposed

A controller's IMU reports its axes in the controller's own body frame, not the
phone/tablet's frame. Upstream only ever read the **device's** internal sensors and
compensated for screen rotation; there was no gamepad path at all, so one was added.

The first version of that path mapped the axes like this:

```kotlin
accel[0] =  values[0] / GRAVITY_EARTH   // wrong
accel[1] =  values[1] / GRAVITY_EARTH   // wrong
accel[2] = -values[2] / GRAVITY_EARTH

gyro[0] = values[0] / 6.0f              // wrong
gyro[1] = values[1] / 6.0f              // wrong
gyro[2] = values[2] / 6.0f
```

This transposes the two in-plane axes. The correct mapping, which is what both the
Joy-Con driver (`src/input_common/drivers/joycon.cpp`) and the SDL driver
(`src/input_common/drivers/sdl_driver.cpp`) converge on, is:

```kotlin
accel[0] =  values[1] / GRAVITY_EARTH
accel[1] = -values[0] / GRAVITY_EARTH
accel[2] = -values[2] / GRAVITY_EARTH

gyro[0] = -values[1] / (2 * PI)          // rad/s -> turns/s
gyro[1] =  values[0] / (2 * PI)
gyro[2] =  values[2] / (2 * PI)
```

**Effect of the bug:** tilting the controller left/right was reported to the game as
tilting it forward/back, and vice versa. Yaw was unaffected.

The `6.0f` divisor was also replaced with `2 * PI`. `6.0f` is a rough approximation of
`2 * PI` (4.5% low), which made reported rotation slightly too fast. The input stack
consumes **turns/s**, so `rad/s / (2 * PI)` is the exact conversion.

### 1.2 Opening Controls from the in-game menu killed the game

Reported symptom: while a game is running, opening the in-game side menu and tapping
**Controls** closes the game. This was not a deliberate shutdown — the activity
**crashed while being paused**:

```
java.lang.RuntimeException: Unable to pause activity
  {com.miHoYo.Yuanshen/org.yuzu.yuzu_emu.activities.EmulationActivity}
Caused by: java.util.ConcurrentModificationException
  at android.hardware.input.InputDeviceSensorManager$InputSensorEventListenerDelegate
        .removeSensor(InputDeviceSensorManager.java:283)
  at android.hardware.input.InputDeviceSensorManager.unregisterListenerInternal(...)
  at android.hardware.input.InputSensorManager.unregisterListenerImpl(...)
  at org.yuzu.yuzu_emu.activities.EmulationActivity.stopMotionSensorListener(...)
  at org.yuzu.yuzu_emu.activities.EmulationActivity.onPause(...)
```

The cause is a platform bug. When a gamepad's sensors are registered, they are served
by `android.hardware.input.InputDeviceSensorManager` rather than the normal
`SystemSensorManager`. Its per-listener delegate removes sensors like this:

```java
for (Sensor s : mSensors) {
    if (sensorEquals(s, sensor)) {
        mSensors.remove(sensor);   // mutating the list being iterated
    }
}
```

Unregistering a listener that holds **more than one** sensor, one sensor at a time,
therefore throws `ConcurrentModificationException`.

**This is not specific to one Android version.** Checking the AOSP sources:

| Branch | `removeSensor(sensor)` | Affected |
| --- | --- | --- |
| `android12-release` | mutates list while iterating | yes |
| `android13-release` | mutates list while iterating | yes |
| `android14-release` | mutates list while iterating | yes |
| `android15-release` | mutates list while iterating | yes |
| `android16-release` | mutates list while iterating | yes |
| `android16-qpr1-release` | mutates list while iterating | yes |
| `android16-qpr2-release` | `mSensors.removeIf(...)` | no |

**Workaround used here.** `SensorManager.unregisterListener(listener)` (the one-argument
overload) forwards `null` as the sensor, and `removeSensor(null)` takes a fast path that
clears the whole list instead of looping:

```java
if (sensor == null) {
    mSensors.clear();
    mSensorEvents.clear();
    return;
}
```

`stopMotionSensorListener()` therefore makes a **single** call,
`unregisterListener(this)`, instead of one call per sensor. This path is correct on
every version above, and `unregisterListenerInternal` still disables the underlying
sensors in the HAL, so no hardware resource is leaked.

### 1.3 Settings handling

`motion_enabled` and the new `motion_source` are registered as runtime-modifiable so
they can be changed while a game is running. `motion_source` is a plain
(non-switchable) `Setting<s32>`, which means it is read and written only in the global
config — per-game configs correctly skip it.

An earlier revision of this branch also wrote `motion_source` from
`ReadAndroidControlValues()`/`SaveAndroidControlValues()`. That was wrong: the key ended
up in both the `[Controls]` and `[Android]` groups, and because the `[Controls]` copy was
written with `\default=true` and read second, a saved selection was silently reset to
the default on every launch. Those calls were removed.

---

## 2. Supported configurations

### Requirements

| Item | Requirement |
| --- | --- |
| Android version | **Android 12 (API 31) or newer** for gamepad motion |
| Android version | Android 7.0 (API 24) or newer for the app itself |
| ABI | `arm64-v8a` (this is what was built and tested) |
| Controller | Must expose its IMU through Android's `InputDevice` sensor API |
| Build flavor | Built and tested as `genshinSpoof` (`com.miHoYo.Yuanshen`) |

Gamepad motion needs `InputDevice.getSensorManager()`, which is API 31+. On older
versions `getSensorManager()` returns `null`, `hasMotionSensors()` returns `false`, and
the code falls back to the device's own sensors — it does not crash.

### Motion source selection

A new **Motion Sensor Source** setting (Settings → Controls, and also in the in-game
quick settings) offers three modes:

| Mode | Behaviour |
| --- | --- |
| **Auto (Gamepad Preferred)** | Use a controller with motion sensors if one is present, otherwise the phone/tablet's own sensors. Default. |
| **Gamepad Only** | Use only the controller's sensors. If no motion-capable controller is attached, motion stays off (logged as `[Motion] No sensor source available`). |
| **Device (Phone/Tablet) Only** | Use only the built-in sensors, as before. |

The mode is applied live: changing it from the in-game quick settings re-registers the
listener immediately, with no game restart.

### Axis convention and key layouts

The mapping above assumes the controller's key layout maps its sensors **one-to-one**
onto data indices X/Y/Z (`sensor 0x00 ACCELEROMETER X`, … `sensor 0x05 GYROSCOPE Z`).

This was verified as identity mapping on the test device for **every** key layout that
declares sensors: `Generic.kl`, all `Vendor_054c_*` (Sony) and `Vendor_057e_Product_2009`
(Nintendo) files. **No Xbox (`Vendor_045e_*`) key layout declares any sensor line**, so
Xbox-style controllers fall back to `Generic.kl`, which is also identity. In practice
this means the mapping holds for Switch-style, PlayStation-style and Xbox-style
controllers alike.

A device carrying a custom **non-identity** sensor mapping would need its own
adjustment; none has been tested.

### What was actually verified

| Area | How it was checked |
| --- | --- |
| Axis mapping | Built `Core::HID::MotionInput` from this tree as a standalone harness and fed it measured controller values. New mapping sends roll→gyro axis 1, pitch→axis 0, yaw→axis 2, matching both reference drivers; the old mapping had roll and pitch swapped. |
| Rotation speed | 90 °/s in → exactly `0.250000` turns/s out; 1:1, no attenuation. |
| Gyro bias | Measured resting bias `|g| = 0.0068` turns/s is below `MotionInput`'s `ThresholdStandard = 0.007`, so it is correctly zeroed rather than integrated into drift. |
| No hidden conversion | Traced the whole runtime path — `VirtualGamepad::SetMotionState` → `InputFromMotion` (deadzone 0, range 1, offset 0) → `TransformToMotion` (pass-through for Motion) → `SanitizeAnalog` → `MotionInput`. The values computed in Kotlin reach the input stack unchanged. |
| Compile output | Disassembled the built APK: `2*PI` (6.2831855) and `GRAVITY_EARTH` (9.80665) are present, the old `6.0f` literal is gone, and `unregisterListener` carries the one-argument signature. |
| Crash cause | Disassembled the **device's own** `framework.jar`: confirmed `removeSensor` iterating `mSensors` while removing, and confirmed the one-argument `unregisterListener` forwards `null`. |
| Crash fix | After the fix, the emulation activity was started and closed normally (`state=FINISHING` → `ActivityRecord.destroyed`), with no new `data_app_crash` entry. All recorded crashes predate the fix. |

---

## 3. Known limitations

1. **Only one device has been tested.** OnePlus Pad 2 Pro (`OPD2413`), Android 16
   (SDK 36), build `AP3A.240617.008`, Snapdragon 8 Elite (`SM8750P`). Behaviour on other
   SoCs, OEM Android builds, or controller firmwares is not established.

2. **Only one controller family has been tested** — one bound to the kernel's
   `hid-nintendo` driver (`Vendor_057e_Product_2009`). PlayStation- and Xbox-style
   controllers are expected to work because their key layouts are identity-mapped, but
   **this was reasoned from the key layout files, not measured on such a controller.**

3. **The exact scale factor of a controller's gyro is not calibrated.** A pad whose IMU
   reports at a different scale than the one tested may feel too fast or too slow. There
   is currently no per-controller calibration UI.

4. **Very slow rotation is intentionally ignored.** `MotionInput` treats rotation below
   `ThresholdStandard = 0.007` turns/s (about **2.52 °/s**) as "at rest". This is
   inherited upstream behaviour and suppresses hand tremor, but it does mean extremely
   gentle rotation produces no output. Note this threshold is close to the measured
   resting bias of the test controller (`0.0068`), so controllers with a noisier gyro
   could see that margin shrink.

5. **Gamepad motion is not calibrated per unit either.** Only the accelerometer is used
   by upstream `MotionInput` for its orientation reset gate (`accel[2] <= -0.9`), and the
   `hid-nintendo` driver deliberately does **not** subtract accelerometer calibration
   offsets, so the reported gravity magnitude is a few percent off nominal
   (measured ≈1.07 g). This is pre-existing upstream behaviour, not introduced here, and
   is well inside the ±7.0 clamp.

6. **Motion is sent as both player 1 and the console device.** The Kotlin side feeds
   `Player1Device` (port 0) and `ConsoleDevice` (port 8) with the same values; the
   console device carries handheld-mode motion. Multi-controller setups (player 2 and
   beyond) have **not** been tested with gamepad motion.

7. **Hot-plug handling is only partially exercised.** Refreshing the listener is skipped
   while the activity is paused, because input-device callbacks are delivered even when
   paused and re-registering sensors then would leak battery. Connecting a controller
   while the game is in the foreground was reasoned through but not measured.

8. **The empirical `6.0f` divisor on the device (phone/tablet) path was deliberately left
   alone.** It is 4.5% away from `2 * PI`, but that path was not reported broken, so
   retuning it was out of scope. Only the new gamepad path uses `2 * PI`.

9. **No automated test coverage.** The repository has no Android unit-test harness, so
   the verification above was done with standalone harnesses and on-device inspection
   rather than committed tests. A future regression in this area would not be caught
   automatically.

10. **Built for one flavor and one ABI** (`genshinSpoof`, `arm64-v8a`). Other flavors and
    ABIs have not been rebuilt.

11. **Not reviewed by upstream.** This is an experimental personal fork; the commit style
    (`[android] …`) and the approach here have not been accepted or discussed upstream.

---

## 4. Reporting a problem

Motion tracing is available to make issues diagnosable. Enable **Extended Logging**
(Settings → Debug), run a game, and move the controller:

```sh
adb logcat -s YuzuNative:I | grep "\[Motion\]"
```

You will get at most one line per second:

```
[Motion] gamepad=true accel=[-0.039, 0.354, -1.013] gyro=[-0.00621, -0.00271, 0.00080] dt=15000us
```

`gamepad=true` means the controller's IMU is being used. The `accel` values are in **g**
and the `gyro` values in **turns/s**. Useful sanity checks:

- At rest and level, `accel[2]` should be close to `-1.0` and `accel[0]`/`accel[1]` near `0`.
- Tilting the controller left/right (roll) should change the **first** gyro component.
- Tilting it forward/back (pitch) should change the **second**.
- Twisting it (yaw) should change the **third**.

When no source is available the log instead says:
`[Motion] No sensor source available (motionSource=…, controllerWithMotion=…)`.

---

## 5. Building

```sh
cd src/android
export JAVA_HOME=<jdk-21>
export ANDROID_HOME=<android-sdk>
./gradlew :app:assembleGenshinSpoofRelease
```

The APK lands in
`src/android/app/build/outputs/apk/genshinSpoof/release/app-genshinSpoof-release.apk`.

Note that the `genshinSpoof` flavor sets `applicationId = "com.miHoYo.Yuanshen"`. Build
a different flavor if you do not want that.
