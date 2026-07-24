# Icon, Sound and Gesture Reference

The complete catalogs of named `Icon`, `Sound`, and `Gesture` values, plus the raw ids they map to. These are enums, so the compiler catches a typo -- `Icon::Hart` will not build, where a bare number never complains.

- [Icons](#icons)
- [Sounds](#sounds)
- [Gestures](#gestures)

## Icons

Used with [`Mouth::show()`](Mouth) and [`Matrix::drawIcon()`](Modules#matrix). These 21 shapes map to the built-in OttoDIYLib mouth table.

| `Icon::` | Description |
| --- | --- |
| `Heart` | A heart |
| `Happy` | Open smile |
| `HappyClosed` | Closed happy mouth |
| `Smile` | A smile |
| `Sad` | A frown |
| `SadOpen` | Open sad mouth |
| `SadClosed` | Closed sad mouth |
| `Angry` | Angry mouth |
| `Surprised` | Big surprise, wide open |
| `SmallSurprise` | A small "oh" |
| `Confused` | Wavy, puzzled mouth |
| `TongueOut` | Sticking the tongue out |
| `Vampire1` | Fangs, variant 1 |
| `Vampire2` | Fangs, variant 2 |
| `Line` | Neutral straight mouth |
| `Diagonal` | A diagonal line |
| `Ok` | A check mark |
| `X` | A cross |
| `Question` | A question mark |
| `Thunder` | A lightning bolt |
| `Culito` | The classic Otto "culito" |

Digits 0 through 9 are shown separately with [`Mouth::showDigit()`](Mouth#digits), not as icons.

The console `mouth <name>` command exposes a common subset by name: `heart happy smile sad angry surprised confused tongue ok x question line`. The full set above is reachable from code.

## Sounds

Used with [`Voice::play()`](Voice) and [`Buzzer::play()`](Modules#buzzer). These 19 sounds are the built-in OttoDIYLib songs.

| `Sound::` | Typical use |
| --- | --- |
| `Hello` | Connection, greeting |
| `Goodbye` | Disconnection |
| `ButtonPushed` | Acknowledging input |
| `Mode1` | Mode switch 1 |
| `Mode2` | Mode switch 2 |
| `Mode3` | Mode switch 3 |
| `Surprise` | Sudden event |
| `OhOoh` | Uh-oh |
| `OhOoh2` | Uh-oh, variant |
| `Cuddly` | Affection |
| `Sleeping` | Going to sleep |
| `Happy` | Success |
| `SuperHappy` | Big success |
| `HappyShort` | Quick positive blip |
| `Sad` | Failure |
| `Confused` | "I do not understand" |
| `Fart1` | A fart |
| `Fart2` | A fart, variant |
| `Fart3` | A fart, variant |

## Gestures

Used with [`Gestures::play()`](Movement#gestures) and [`LegServos::playGesture()`](Modules#legservos). A gesture combines movement, a face on the matrix, and a sound. These 13 map to the OttoDIYLib `Otto*` gesture ids.

| `Gesture::` | Description |
| --- | --- |
| `Happy` | A happy little dance |
| `SuperHappy` | An excited dance |
| `Sad` | Droops and frowns |
| `Sleeping` | Nods off |
| `Fart` | Exactly what you think |
| `Confused` | Puzzled wobble |
| `Love` | Hearts and a sway |
| `Angry` | Stomps |
| `Fretful` | Anxious jitter |
| `Magic` | A magical flourish |
| `Wave` | A greeting wave |
| `Victory` | A triumphant pose |
| `Fail` | A defeated slump |

> **Note**
> Gestures move the legs, so they honour `Legs::disable()`. On the bench, a
> disabled robot performs no gesture at all rather than the face and sound
> without the movement.

### App protocol ids

The [Otto DIY app](Bluetooth-and-the-Otto-App#the-app-protocol-in-detail) refers to gestures and sounds by number. `AppLink` maps them in the same order the official firmware uses: gesture `H 1` is `Gesture::Happy`, sound `K 1` is `Sound::Hello`, and so on down each list above.
