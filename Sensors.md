# Sensors

- [Introduction](#introduction)
- [Touch](#touch)
- [Ears: the microphone](#ears-the-microphone)
- [Light](#light)
- [Balance: the motion sensor](#balance-the-motion-sensor)
- [Testing a sensor before you trust it](#testing-a-sensor-before-you-trust-it)

## Introduction

Beyond the distance sensor -- which has its own page, [Eyes](Eyes) -- Otto can carry four more senses. Each is optional, and each stays quiet and harmless when the hardware is not there.

| Facade | Module | Hardware | Needs enabling |
| --- | --- | --- | --- |
| `Touch` | `TouchSensor` | TTP223 touch pad, or a push button | No |
| `Ears` | `SoundSensor` | Analog microphone | No |
| -- | `LightSensor` | Photoresistor (LDR) | No |
| `Balance` | `Mpu6050` | MPU-6050 / GY-521 | Yes |

Sensors on analog pins need no initialisation: an unconnected pin simply returns noise. The MPU-6050 speaks I2C and must be enabled in the configuration.

## Touch

```cpp
if (Touch::isTouched()) Mouth::show(Icon::Happy);
if (Touch::wasTapped()) Gestures::play(Gesture::Happy);
```

The two calls answer different questions:

- **`isTouched()`** -- is the pad being held right now? True for as long as contact lasts, which means a single touch triggers it on many consecutive loop iterations.
- **`wasTapped()`** -- has a new touch happened since the last call? True exactly once per touch. Call it every `loop()` iteration; it detects the state *change*.

Prefer `wasTapped()` for anything that should fire once -- toggling a mode, starting a dance, counting taps:

```cpp
void loop() {
  if (Touch::wasTapped()) {
    dancing = !dancing;
    Mouth::show(dancing ? Icon::Happy : Icon::Line);
  }
  if (dancing) Legs::jitter(1);
}
```

### Momentary and toggle sensors

TTP223 boards ship in two modes, and kits are inconsistent about which:

- **Momentary** -- the output is HIGH only while you touch it. This is the default assumption.
- **Toggle** -- the output flips state on every touch and stays there.

In toggle mode, `isTouched()` reports the latched state, not whether a finger is present -- so it is nearly meaningless. `wasTapped()` detects a change either way and is the call that works in both modes.

Declare which one you have so the rest of the framework agrees with your hardware:

```cpp
OttoConfig cfg;
cfg.touch.toggleMode = true;
cfg.touch.pin        = A0;    // default
OttoFlow::start(cfg);
```

## Ears: the microphone

```cpp
uint8_t loudness = Ears::loudnessPercent();               // 0..100
if (Ears::hearsSoundLouderThanPercent(60)) { /* a clap */ }
```

Sound is a wave, so a single ADC sample can land on a zero crossing and read as silence even during a shout. Both calls therefore sample for a short window -- 50 ms by default -- and report the **peak**.

A clap-to-start sketch:

```cpp
void loop() {
  if (Ears::hearsSoundLouderThanPercent(70)) {
    Voice::play(Sound::Happy);
    Legs::jump();
  }
}
```

Find your threshold empirically: run `mic` in the [Serial Console](Serial-Console), watch the idle level in your room, and set the threshold well above it. Cheap microphone boards also have a physical gain potentiometer that changes everything -- set it once and leave it alone.

The [`SoundSensor`](Modules#soundsensor) module underneath exposes the raw value and a custom window:

```cpp
int raw = SoundSensor::rawLevel();                       // 0..1023
uint8_t p = SoundSensor::loudnessPercent(200);           // longer window
bool loud = SoundSensor::isLouderThanPercent(60, 200);
```

## Light

The photoresistor has no facade -- the module name already says exactly what it is:

```cpp
uint8_t brightness = LightSensor::brightnessPercent();    // 0 dark .. 100 bright
if (LightSensor::isDarkerThanPercent(20))  Gestures::play(Gesture::Sleeping);
if (LightSensor::isBrighterThanPercent(80)) Mouth::show(Icon::Surprised);
int raw = LightSensor::raw();                             // 0..1023
```

Brighter light gives a higher percentage, matching the official `Otto_photoresistorTest` example. If yours reads backwards, your divider is wired the other way round -- swap the LDR and the fixed resistor, or invert the value in your sketch.

The default pin is `A7`. Official single-sensor examples use `A0`, so change it if you followed one of those:

```cpp
OttoConfig cfg;
cfg.lightSensor.pin = A0;
OttoFlow::start(cfg);
```

## Balance: the motion sensor

The MPU-6050 (sold as the GY-521 board) is a 3-axis accelerometer plus a 3-axis gyroscope on I2C -- Otto's inner ear. OttoFlow talks to it with a small built-in driver, so no extra library is needed.

Wire it to the Nano's I2C pins, `A4` (SDA) and `A5` (SCL), then enable it:

```cpp
OttoConfig cfg;
cfg.mpu6050.enabled = true;
OttoFlow::start(cfg);
```

Then:

```cpp
float pitch = Balance::pitchDegrees();     // nose up or down, 0 = level
float roll  = Balance::rollDegrees();      // leaning left or right, 0 = level

if (Balance::isUpsideDown())                 Voice::play(Sound::OhOoh);
if (!Balance::isLevelWithinDegrees(20))      Mouth::show(Icon::Confused);
if (Balance::isShakenHarderThanG(0.6))       Gestures::play(Gesture::Fretful);
```

- **`pitchDegrees()` / `rollDegrees()`** are computed from gravity, so they are trustworthy when Otto is standing or moving slowly, and noisy in the middle of a jump.
- **`isShakenHarderThanG()`** compares total acceleration against 1 g. Any deviation larger than the threshold means a shake, a bump, or being picked up.

The [`Mpu6050`](Modules#mpu6050) module gives you the raw axes:

```cpp
float x, y, z;
Mpu6050::readAccelerationG(x, y, z);     // g, 1.0 = earth gravity
Mpu6050::readRotationDps(x, y, z);       // degrees per second
float tempC = Mpu6050::temperatureC();   // the chip's own thermometer
bool ok = Mpu6050::isConnected();
```

`isConnected()` returns `false` when the sensor does not answer on the bus -- the first thing to check when tilt values look frozen. If your board has AD0 pulled high, set `cfg.mpu6050.i2cAddress = 0x69`.

Fall detection and get-up behaviours built on this sensor are on the [Roadmap](Roadmap#more-add-on-modules).

## Testing a sensor before you trust it

Do not debug a sensor from inside a behaviour. Bring it up on its own in the [Serial Console](Serial-Console):

```
> dist
23 cm
> touch
touched
> light
64 %
> mic
12 %
> tilt
pitch -1.4  roll 0.8
> watch mic
```

`watch` streams a sensor live and prints only when the value actually changes, so you can wave a hand or clap and watch the numbers follow.
