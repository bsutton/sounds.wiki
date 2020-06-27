# SoundRecorder

The `SoundRecorder` class provides an api for recording audio.

If you need a widget then you should be using `SoundRecorderUI`.

The `SoundRecorder` class records audio into a [Track](Track).

As of this time the `SoundRecorder` can only record into a Track that has been created using `Track.fromFile()`.

## MediaFormat selection
The Track defines the [MediaFormat](MediaFormat) that will be used to record the audio. You should select the MediaFormat carefully. 
NativeMediaFormat.aacAdts is generally the best chooice as it is supported on both platforms.

### Native MediaFormat 
Each platform (Android/iOS) natively supports a small set of MediaFormat. If you choose a non native MediaFormat then `Sounds` throw a MediaFormatNotSupportedException.

To obtain a recording in a not native MediaFormat record the audio and then use the `Sounds_codec` package to transcode the results into the desired MediaFormat.


The follow table details the navively support MediaFormat on each platform.

|                 | AAC | OGG/Opus | CAF/Opus | MP3 | OGG/Vorbis | PCM |
| :-------------- | :-: | :------: | :------- | :-- | :--------- | :-- |
| iOS      | Yes |   Yes    | Yes      | No  | No         | Yes |
| Android  | Yes |    No    | No       | No  | No         | No  |



## Recording
To record you must specify the `Track` to record into using the `Track.fromFile` constructor.
The Track file MUST exists and should be empty. When you start recording any existing content will be deleted.

Once you have finished recording you MUST release the recorder.

When you have finished with your `SoundRecorder` you MUST call `SoundRecorder.release()`.

In the following example we create a temporary file to recording. 

Create a track and then recording into the track. Once recording is stopped the `onStopped` method will be called. 

When the play the recording to the user use QuickPlay and finally when QuickPlay completes we delete the temporary recording.

In the real world you probably want to save the recording rather than just deleting it.

```dart
var recording = Track.tempFile(MediaFormat.aacAdts);
var track = Track.fromFile(recording);
var recorder = SoundRecorder();
recorder.onStopped = ({wasUser}) {
	recorder.release();
    /// recording has finished so play it back to the user.
	var quickPlay = QuickPlay.fromTrack(track);
     quickPlay.onStopped(() {
         /// delete the temp file now we are done with it.
         File(recording).delete();
     });
});
recorder.record(track);

...


recorder.stop();

```

# Permissions
In order to record audio you need to request access to the devices microphone.

`Sounds` will NOT request permissions. It is your responsibliy to ensure that the appropriate permissions have been granted.

If the appropriate permissions are not available a `RecordingPermissionException` will be thrown.

You might want to look at the package [permission_handler](https://pub.dev/packages/permission_handler) to obtain the required permissions.


The `SoundRecorder` class however does provide method to delay the permission request until it is actually required. `SoundRecorder` provides a callback that is called just before recording starts. You can use this call back to prompt the user for the required permissions.

```dart
var recorder = SoundRecorder();
recorder.onRequestPermissions(() => askUserForPermission());
recorder.start(track);
```

# Encoding
When you start a recording you can control the quality of the recording.

Note: this api is under review and the quality settings may be moved to a proposed class `MediaFormat`.

```dart
var recorder = SoundRecorder();
recorder.start(track, sampleRate: 16000,
    numChannels: 1,
    bitRate: 16000,
    audioSource: AudioSource.mic,
    quality: Quality.low);
```

The above examples uses the default values so you can exclude any you don't need to change.

# Audio Source
When recording you may want to choose the audio source.

The default audio source is the microphone. The set of supported sources is platform dependant.

TODO: provide a table of supported sources and what we do when an invalid source is passed.

You choose the audio source when calling `SoundRecorder.start()`.

```dart
var recorder = SoundRecorder();
recorder.start(track, 
    audioSource: AudioSource.mic);
```

See the [AudioSource](AudioSource) class for details on the available sources.


## Monitoring progress
Whilst recording you may want to monitor the progress of the recording. You can do this using by calling `SoundRecorder.dispositionStream`.

```dart
Stream<RecordingDisposition> stream = SoundRecorder(). dispositionStream(Duration(milliseonds: 100));
```

Typically you would consume the stream using a Flutter `StreamBuilder` but how you us it is up to you.

When subscribing to a `SoundRecorder` stream you may set an intervale. By default you will recieve an stream event every 10 milliseconds.

The `RecordingDisposition` object provided by the stream contains both the current duration of the recording and the current decibels (how load it is).


```dart
class RecordingDisposition {
  final Duration duration;
  final double decibels;
}
```

## Stopping a recording

To stop a recording you call `SoundRecorder.stop()`.

```dart
var recorder = SoundRecorder();
recorder.record(Track.fromFile('path to file', mediaFormat: MediaFormat.aacAdts));


/// some widget event
void onTap()
{
	recorder.stop();
}
```

## Pause recorder
You can pause the recording at any point between calling start/stop.

On Android this API verb needs al least SDK-24.

```dart
recorder.pause();
```

#### Resume recorder

If you pause the recording you need to resume the recording.

On Android this API verb needs al least SDK-24.

```dart
recoder.resume();
```

## cleanup

Create a recorder you must ensure that you call `release()` on the recorder instance. If you fail to call release then you make stop other applications (and your own app) from doing any more recording.

You MUST also ensure that the recorder has been stopped when your widget is detached from the ui.
Overload your widget's dispose() method to stop the recorder when your widget is disposed.

```dart
@override
void dispose() {
	recorder.release();
	super.dispose();
}
```
