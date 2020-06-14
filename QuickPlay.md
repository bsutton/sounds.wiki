# Overview

QuickPlay provides the simplest method to play audio.

QuickPlay does not provide a UI and will play the audio from start to end.

QuickPlay is ideal for playing short sounds.

QuickPlay supports playback from any type of Track as well as directly from a number of common sources.

* Asset via Track.fromAsset
* Buffer via Track.fromBuffer
* File via Track.fromFile
* URL via Track.fromFile
* File via QuickPlay.fromFile
* URL via QuickPlay.fromURL
* Buffer via QuickPlay.fromBuffer

## Play an asset
```dart
var track = Track.fromAsset('assets/rock.wav');

QuickPlay.fromTrack(track);
```

You can also set the volume of playback.

The volume must be a value between 0.0 and 1.0 (11 will not work).
The default volume is 0.5.


```dart

var track = Track.fromAsset('assets/rock.wav');

QuickPlay.fromTrack(track);
```

## Set the volume.

```dart
var track = Track.fromAsset('assets/rock.wav');

QuickPlay.fromTrack(track, volume: 1.0);
```

## Play from a URL
```dart

var track = Track.fromURL('https://web.address/rock.wav');

QuickPlay.fromTrack(track);
```
