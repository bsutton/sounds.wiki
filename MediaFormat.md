# Overview
The `MediaFormat` class allows you to select the Codec and Container to record to and when doing conversions.

Both Android and iOS are able to automatically detect the format of and audio file when doing playback. You simply have make certain that you select a supported MediaFormat.




## Codec compatibility

The following codecs are supported by sounds:

|                 | AAC/ADTS | Opus/Ogg | Opus/Caf | MP3 | OGG/Vorbis | PCM |
| :-------------- | :-: | :------: | :------- | :-- | :--------- | :-- |
| iOS recording     | Yes |   Yes    | Yes      | No  | No         | Yes |
| iOS playback     | Yes |   Yes    | Yes      | Yes | No         | Yes |
| Android recording | Yes |    No    | No       | No  | No         | No  |
| Android playback | Yes |   Yes    | No       | Yes | Yes        | Yes |

This table will be updated as codecs are added.


See the [codec](https://pub.dev/documentation/sounds/latest/codec/codec-library.html) documentation for details on the supported codecs.