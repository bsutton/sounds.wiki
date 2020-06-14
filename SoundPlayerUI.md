# Overview

The SoundPlayerUI provides a Playback widget styled after the HTML 5 audio player.


<img src="https://raw.githubusercontent.com/bsutton/sounds.wiki/master/SoundPlayerUI.png" />

[[https://github.com/bsutton/sounds.wiki/blob/master/images/SoundPlayerUI.png|alt=octocat]]

The SoundPlayerUI widget allows you to playback audio from multiple sources:
* File
* Asset
* URL
* Buffer

Example:
```dart

Track track;

void initState()
{
   track = Track.fromAsset('assets/rock.mp3');
}

Widget build(BuildContext build)
{
    return SoundPlayerUI.fromTrack(track);
}

```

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