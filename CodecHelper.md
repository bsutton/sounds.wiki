# Overview

The CodecHelper class provides some convenience methods for dealing with Codecs.

Note: this class is under review and is likely to change.

# Informations on a audio file

There are two utilities functions that you can use to have informations on a file.

- CodecHelper.FFmpegGetMediaInformation(_<A_file_path>_);
- CodecHelper.duration(_<A_file_path>_)

The informations got with FFmpegGetMediaInformation() are [documented here](https://pub.dev/packages/flutter_ffmpeg).
The integer returned by CodecHelper.duration() is an estimation of the number of milli-seconds for the given record.

```dart 
int duration = await CodecHelper.duration( this._path[_codec.index] );
Map<dynamic, dynamic> info = await CodecHelper.FFmpegGetMediaInformation( uri );
```