| **`Contents`** |
| -------------- |
| [`Muxing`](https://github.com/devrath/androidMultimediaApi/wiki/Terminologies#muxing) |
| [`Demuxing`](https://github.com/devrath/androidMultimediaApi/wiki/Terminologies#demuxing) |
| [`Muxing` and `Demuxing` in together](https://github.com/devrath/androidMultimediaApi/wiki/Terminologies#muxing-and-demuxing-in-together) |
| [`Media Containers`](https://github.com/devrath/androidMultimediaApi/wiki/Terminologies#media-containers) |



### `Muxing`
* `Muxing` is also called `multiplexing`.
* `Muxing` plays an important role in video processing.
* `Muxing` means weaving together many elements.
* We can also say as `taking multiple inputs` -> `Then` -> `Weaving them together` -> `Then` -> `Sending them over a single output line`.
* `Ex`: Multiplexing example we can consider multiple calls traveling on a wire and all are different, Thus a single wire is sending many signals simultaneously.
* It is an efficient way of sending multiple inputs in a single line. A handy way in broadcasting.
* `Muxing` is when you have more inputs than outputs. Here we are selecting some inputs in a collection of inputs and deciding which is the output.


### `Demuxing`
* `Demuxing` is also called `de-multiplexing`.
* `Demuxing` is an abbreviation of `de-multiplexing`.
* It is the process of reading a multi-part stream and saving each part.
* Parts of stream include `audio`, `video`, `subtitles`.
* `Demuxing` is when you have a large number of outputs than the inputs. You select which of the inputs from the outputs.

### `Muxing` and `Demuxing` in together.
* `Muxing` and `Demuxing` are just the reverse operations of each other.
* If you have something `muxed`, You can `demux` and vis-versa, If you have something `demux` you can `mux` it
* `Muxing it wrapping` and `Demusing is unwapping`

### `Media Containers`
* Some Examples for media containers are 
  * Mp4
  * WebM
  * Avi etc.
* These are some examples of the containers for media.
* We have `video`, `audio`, `subtitles` etc and all these are wrapped together. 
* `Wrapped together` is also called `muxed together`. 
* So when you are creating a media file like `mp4`, below are muxed together to form an output file.
  * We have video from the camera.
  * We have audio from the microphone.
* When you play that file of `mp4`. Your player demuxes it, It pulls out the video to play in `video`, It pulls out `audio` to play in the speaker if any subtitles it draws them to be drawn in the bottom.
