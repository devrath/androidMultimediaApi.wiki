| `Contents` |
| ---------- |
| [High-level diagram of media recorder flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#high-level-diagram-of-media-recorder-flow) |
| [Detailed-level diagram of media recorder flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#detailed-level-diagram-of-media-recorder-flow) |

### `High-level diagram of media recorder flow`
<p align="center">
  <img src="https://github.com/devrath/androidMultimediaApi/blob/main/assets/media_recorder_high_level.png">
</p>

* Compared to `media player`, The `media recorder` is the inverse version of it. 

### `Detailed-level diagram of media recorder flow`
<p align="center">
  <img src="https://github.com/devrath/androidMultimediaApi/blob/main/assets/media_recorder_detailed_level.png">
</p>

* The media Recorder is a combination of media codecs that include `audio/video` codecs.
* The data from the codecs is passed into the `media muxer` that generates a `video file`.