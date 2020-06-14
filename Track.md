# Track
The Track class holds track information as well as the audio media.

Sounds plays audio from a `Track` and records into a `Track`.

The Track class has the following constructors:
* `Track.fromFile`
* `Track.fromAsset`
* `Track.fromBuffer`
* `Track.fromURL`

Each constructor loads audio media from a different source.

Tracks also allow you to store meta data about the track:

```dart
var track = Track.fromFile('assets/rock.mp3');
track.title = 'Quarantine Jig';
track.artist = 'The Jiggy Kids';
```

To play a track from an asset use:

```dart
var track = Track.fromAsset('asset/somfile.aac');
QuickPlay.fromTrack(track);
```

To play a track from a file use:
```dart
var track = Track.fromFile('/path/to/media');
QuickPlay.fromTrack(track, volume: 1.0);
```

To play a track from a buffer use:

```dart
Track.fromBuffer(buffer)
QuickPlay.fromTrack(track, volume: 1.0);
```

To play a track from a url use:

```dart
Track.fromBuffer('https://some_url/rock.mp3');
QuickPlay.fromTrack(track, volume: 1.0);
```


