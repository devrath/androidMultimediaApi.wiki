| `Contents` |
| ---------- |
| [Hierarchy of API](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#hierarchy-of-api) |
| [High-level diagram of media player flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#high-level-diagram-of-media-player-flow) |
| [Detailed-level diagram of media player flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#detailed-level-diagram-of-media-player-flow) |
| [High-level diagram of media recorder flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#high-level-diagram-of-media-recorder-flow) |
| [Detailed-level diagram of media recorder flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#detailed-level-diagram-of-media-recorder-flow) |




### `Hierarchy of API`
<p align="center">
  <img src="https://github.com/devrath/androidMultimediaApi/blob/main/assets/hierarchy.png">
</p>

* When we want to do more than just `recording` a media and `capturing` a media. We need to use `Low level media API's`

### `High-level diagram of media player flow`
<p align="center">
  <img src="https://github.com/devrath/androidMultimediaApi/blob/main/assets/high_level_diagram.png">
</p>

* Higher lever is represented as having a data source which can be a remote data source.
* The player that encodes/decodes the data source depending on the data source.
* There is a surface that plays the information from the player.

### `Detailed-level diagram of media player flow`
<p align="center">
  <img src="https://github.com/devrath/androidMultimediaApi/blob/main/assets/detaileddiagram.png">
</p>

* Adding to the points of higher level diagram, Here we divide the `media player` into further parts
  * `MediaExtractor`
  * `Media Codec`
    * `Audio Decoder`
    * `Video Decoder`
  * Some items to handle the cryptic parts of the stream
    * `Media DRM`
    * `Media Crypto`
* `MediaExtractor` combined with the 2 `media-codecs` are used to extract the individual data packets from `data-source`.
* To handle the encrypted video, You will need a `media-DRM` to manage the session and `media-crypto` to interact with video codec.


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