# Install

For details on adding as a dependency to project, view the [documentation](https://flutter.io/using-packages/).


See the install instructions at and details on the latest version:

[pub.dev](https://pub.dev/packages/sounds#-installing-tab-)


# Flavors
Sounds comes in two flavors :
- the **FULL** flavor : sounds
- the **LITE** flavor : sounds_lite

The big difference between the two flavors is that the **LITE** flavor does not have `mobile_ffmpeg` embedded inside.
There is a huge impact on the memory used, but the **LITE** flavor will not be able to do some codecs :
- Playback OGG/OPUS on iOS
- Record OGG_OPUS on iOS
And will not be able to offer some helping functions, like `CodecHelper.FFmpegGetMediaInformation()` or `CodecHelper.duration()`

Add `sounds` or `sounds_lite` as a dependency in pubspec.yaml. The actual versions are `^sound: 0.8.0` and `^sounds_lite: 0.8.0`

Note: going forward codec support will be moved into a separate set of packages.

```
dependencies:
  flutter:
    sdk: flutter
  sounds: ^0.8.0
```
or
```
dependencies:
  flutter:
    sdk: flutter
  sounds_lite: ^0.8.0
```

The Sounds sources [are here](https://github.com/bsutton/sounds).