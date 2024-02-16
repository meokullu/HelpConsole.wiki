### Melody
Melody class holds `int[]` array named `Notes~. Combination of three elements as [frequency-beeping duration-waiting duration] create a simple `Melody`. First integer value indicates frequency of sound, second integer value indicated duration of sound and third integer value indicates waiting until frequency of sound played as given duration.

#### Built-in melodies
```
Beep(Warning);
```
* Default warning Melody.

```
Beep(Welcome);
```
* Default welcome Melody.

```
Beep(Success);
```
* Default success Melody.

### Beeping
```
Beep(Melody melody);
```
* Plays provided melody.

### Sleeping
```
Sleep(int duration);
```
* Set console's title as "sleeping xx ms" while sleeping then it sets console title back as previous.

#### Sleeping with beeping.
```
SleepWithBeeping(int duration);
```
* During sleeping, it plays a `Melody` which has on/off sounds.