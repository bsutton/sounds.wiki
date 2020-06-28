# Overview
The `MediaFormat` class allows you to select the Codec and Container when record and when doing audio conversions.

Both Android and iOS are able to automatically detect the format of an audio file when doing playback. You simply have make certain that your audio file is encoded using one of the  supported MediaFormats.

If you need to do audio conversions the [sounds_codec](https://github.com/bsutton/sounds_codec) project (a work in progress) is intended to provide conversions between MediaFormats.




## MediaFormat compatibility

The following codecs are supported by sounds:

|                 | ADTS/AAC | Ogg/Opus | Caf/Opus | MP3 | OGG/Vorbis | PCM |
| :-------------- | :-: | :------: | :------- | :-- | :--------- | :-- |
| iOS recording     | Yes |   Yes    | Yes      | No  | No         | Yes |
| iOS playback     | Yes |   Yes    | Yes      | Yes | No         | Yes |
| Android recording | Yes |    No    | No       | No  | No         | No  |
| Android playback | Yes |   Yes    | No       | Yes | Yes        | Yes |

This table will be updated as MediaFormats are added.


See the [MediaFormat](https://pub.dev/documentation/sounds/latest/mediaformat/mediaformat-library.html) documentation for details on the supported MediaFormat.


# Android
For a complete list of Audio Codecs supported on Android
https://developer.android.com/guide/topics/media/media-formats
