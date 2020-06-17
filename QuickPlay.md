# Overview

QuickPlay provides the simplest method to play audio.

QuickPlay does not provide a UI and will play the audio from start to end.

You have no control over the audio once it starts but you don't have to do any cleanup once it completes.


QuickPlay is ideal for playing short sounds.

QuickPlay supports playback from any type of Track as well as directly from a number of common sources.

| Source | Constructor |
| --- | --- |
| Asset | QuickPlay.fromTrack(Track.fromAsset())
| Buffer | QuickPlay.fromTrack(Track.fromBuffer())
| File | QuickPlay.fromTrack(Track.fromFile())
| URL | QuickPlay.fromTrack(Track.fromFile())
| File | QuickPlay.fromFile()
| URL |QuickPlay.fromURL()
| Buffer  | QuickPlay.fromBuffer()

## Play an asset
```dart
var track = Track.fromFile('/some/path/on/your/phone/rock.wav');
QuickPlay.fromTrack(track);

QuickPlay.fromAsset('beep.aac', volume: 0.5);
QuickPlay.fromTrack(Track.fromAsset('assets/ring.aac'), volume: 0.5);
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
# onStopped
If you need a notification when `QuickPlay` completes then you can register a callback.


```dart
var track = Track.fromAsset('assets/rock.wav');

var quickPlayer = QuickPlay.fromTrack(track, volume: 1.0);
quickPlayer.onStopped(() => print('playback has ended'));

```

