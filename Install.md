# Overview
To add the `Sounds` package to your Flutter Project you need to:

* Add a dependency to your pubspec.yaml
* Update `plist.info` in you iOS configuration
* Update `AndroidManifest.xml` in you Android Configuration.

## Adding `Sounds` to your pubspec.yaml

For background on Flutter dependency management you can read: [documentation](https://flutter.io/using-packages/).

Open you pubspec.yaml file and find the `dependencies` section.

``` yaml
dependencies:
  sounds: ^0.8.0
```  

To determine the latest version of `Sounds` see the install details at [pub.dev/sounds](https://pub.dev/packages/sounds#-installing-tab-).

## Update iOS configuration.
See the details on updating your project's [iOS Configuration](IOSConfiguration)


## Update Android configuration.
See the details on updating your project's [Android Configuration](AndroidConfiguration)


# Flavors
`Sounds` comes in two flavors :
- the **FULL** flavor : sounds
- the **LITE** flavor : sounds_lite

The big difference between the two flavors is that the **LITE** flavor does not have `mobile_ffmpeg` embedded inside.

There is a huge impact on the memory used, but the **LITE** flavor does not support all Codecs.
- Playback OGG/OPUS on iOS
- Record OGG_OPUS on iOS


The **LITE* version also does not support some of the helping functions, like `CodecHelper.FFmpegGetMediaInformation()` or `CodecHelper.duration()`

Add `sounds` or `sounds_lite` as a dependency in pubspec.yaml. The actual versions are `^sound: 0.8.0` and `^sounds_lite: 0.8.0`

Note: going forward codec support will be moved into a separate set of packages.

