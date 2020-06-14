# Overview

The SoundPlayerUI provides a Playback widget styled after the HTML 5 audio player.

<img src="https://raw.githubusercontent.com/bsutton/sounds/master/images/SoundPlayerUI.png"/>

The player displays a loading indicator and allows the user to pause/resume/skip via the progress bar.

You can also pause/resume the player via an api call to SoundPlayerUI's state using a GlobalKey.


The SoundPlayerUI widget allows you to playback audio from multiple sources:
* File
* Asset
* URL
* Buffer

## Example:
```dart

Track track;

/// global key so we can pause/resume the player via the api.
var playerStateKey = GlobalKey<SoundPlayerUIState>();

void initState()
{
   track = Track.fromAsset('assets/rock.mp3');
}

Widget build(BuildContext build)
{
    var player = SoundPlayerUI.fromTrack(track, key: playerStateKey);
    return 
        Column(child: [
            player,
            RaisedButton("Pause", onPressed: () => playerState.currentState.pause()),
            RaisedButton("Resume", onPressed: () => playerState.currentState.resume())
        ]);
}

```

Sounds uses [Track](Track) as the primary method of handing around audio data.


You can also dynamically load a `Track` from when the user clicks the 'Play' button on the SoundPlayerUI widget. 
This allows you to delay the decision on what Track is going to be played until the user clicks the 'Play' button.

```dart

Track track;


void initState()
{
   track = Track.fromAsset('assets/rock.mp3');
}

Widget build(BuildContext build)
{
    return SoundPlayerUI.fromLoader((context) => loadTrack());
}

Future<Track> loadTrack()
{
    Track track;
    track = Track.fromAsset('assets/rock.mp3');

    track.title = "Asset playback.";
    track.artist = "By sounds";
}

```