| `Contents` |
| ---------- |
| [High-level diagram of media player flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#high-level-diagram-of-media-player-flow) |
| [Detailed-level diagram of media player flow](https://github.com/devrath/androidMultimediaApi/wiki/Low-level-API-hierarchy#detailed-level-diagram-of-media-player-flow) |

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

* Adding to the points of higher-level diagram, Here we divide the `media player` into further parts
  * `MediaExtractor`
  * `Media Codec`
    * `Audio Decoder`
    * `Video Decoder`
  * Some items to handle the cryptic parts of the stream
    * `Media DRM`
    * `Media Crypto`
* `MediaExtractor` combined with the 2 `media-codecs` are used to extract the individual data packets from `data-source`.
* To handle the encrypted video, You will need a `media-DRM` to manage the session and `media-crypto` to interact with the video codec.
