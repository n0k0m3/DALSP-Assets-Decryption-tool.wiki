## Not encrypted

| File Types       | Notes                                                                                                                                                           |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `moc, moc3, mtn` | Live2D project files                                                                                                                                            |
| `fnt, tff`       | Font files                                                                                                                                                      |
| `plist`          | `main\particles`                                                                                                                                                |
| `tmx`            | `main\titledmap`                                                                                                                                                |
| `wav`            | `patch\modle\bust_<char>\bust_<id>_<specchar>\modle\bust\sounds`                                                                                                |
| `gif`            | `main\icon\chatEmotion`                                                                                                                                         |
| `spine`          | Spine version 2.1.27, animations/spine Project file, view with [SpineViewer](https://github.com/DALFC/spine-runtimes/raw/2.1.28/Skeleton%20Viewer%202.1.28.jar) |
| `skel`           | Spine version 2.1.27, `skel.bytes` type, convert using [SpineConverter](https://github.com/brachna/SpineConverter2.1.27) to json                                |
| `path`           | Used with lua module `TFFramework.algorithm.PathFinder` for `MapParser`                                                                                         |
| Some `json`      | Package info or SDK info                                                                                                                                        |
| `luaprj`         | XML index all lua modules                                                                                                                                       |
| `txt`            | `UINameFormat.txt`                                                                                                                                              |
| `fsh`,`vsh`      | `OpenGL` fragment shaders and vertex shaders                                                                                                                    |

## Encrypted

| Header                   | Decryption Method                    | File Types                           | Status |
| ------------------------ | ------------------------------------ | ------------------------------------ | ------ |
| `F8` `8B` `2B`           | (LZ4) `decryptLZ4` then `decryptZIP` | Some `png` (`RIFF WEBP` based)       | Yes    |
| `F8` `8B` `2D` (or `3D`) | (GZIP_DEFLATE) `decryptZIP`          | `png`, `jpg`, `lua`, `json`, `atlas` | Yes    |
| `FB` `1B` `9D`           | `AudioDecoderMp3::decodeToPcm`       | `mp3`, `mp4`                         | Yes    |

## Unknown:

None

## Notes:

- ~~Some `png`,`jpg` after decryption needs to be unpacked and alpha channel restored~~ (already implemented)
- ~~Some `mp4` were encrypted multiple times -> loop decryption~~ (already implemented)
- `tmp` - bugged assets, maybe any encryption method above (example: `<patch_obb>\sound\10103\gwvFE8F.tmp` -> `mp3` file)
- (Thanks Binah#0998 @DALFC) Spine model used is a hybrid of 2.1.27 and 2.1.25. Use the [SpineViewer](https://github.com/DALFC/spine-runtimes/raw/2.1.28/Skeleton%20Viewer%202.1.28.jar) linked to view the model. The source code of the binary is at https://github.com/DALFC/spine-runtimes
- (Thanks LeonNeol#6672 for the report) Some video assets (`summon_<spiritname>`) are encoded in H264 10 bits, which are not playable in default players in some OSes due to the need of hardware decoder. Please use a player/browser that support hardware decoding out of the box. For example: VLC/Chrome on all platform; Potplayer on Windows/MacOS/Linux; Infuse, KMPlayer on iOS; MX Player on Android
