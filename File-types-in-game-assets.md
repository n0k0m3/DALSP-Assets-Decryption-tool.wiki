## Not encrypted

| File Types       | Notes                                                                                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `moc, moc3, mtn` | Live2D project files                                                                                                                                                             |
| `fnt, tff`       | Font files                                                                                                                                                                       |
| `plist`          | `main\particles`                                                                                                                                                                 |
| `tmx`            | `main\titledmap`                                                                                                                                                                 |
| `wav`            | `patch\modle\bust_<char>\bust_<id>_<specchar>\modle\bust\sounds`                                                                                                                 |
| `gif`            | `main\icon\chatEmotion`                                                                                                                                                          |
| `spine`          | Spine version 2.1.27, animations/spine Project file, view with [SpineViewer](https://web.archive.org/web/20150421203120if_/http://esotericsoftware.com/files/skeletonViewer.jar) |
| `skel`           | Spine version 2.1.27, `skel.bytes` type, convert using [SpineConverter](https://github.com/brachna/SpineConverter2.1.27) to json                                                 |
| `path`           | Used with lua module `TFFramework.algorithm.PathFinder` for `MapParser`                                                                                                          |
| Some `json`      | Package info or SDK info                                                                                                                                                         |
| `luaprj`         | XML index all lua modules                                                                                                                                                        |
| `txt`            | `UINameFormat.txt`                                                                                                                                                               |
| `fsh`,`vsh`      | `OpenGL` fragment shaders and vertex shaders                                                                                                                                     |

## Encrypted

| Header                   | Decryption Method                    | File Types                           | Status |
| ------------------------ | ------------------------------------ | ------------------------------------ | ------ |
| `F8` `8B` `2B`           | (LZ4) `decryptLZ4` then `decryptZIP` | Some `png` (`RIFF WEBP` based)       | Yes    |
| `F8` `8B` `2D` (or `3D`) | (GZIP_DEFLATE) `decryptZIP`          | `png`, `jpg`, `lua`, `json`, `atlas` | Yes    |
| `FB` `1B` `9D`           | `AudioDecoderMp3::decodeToPcm`       | `mp3`, `mp4`                         | Yes    |

## Unknown:

None

## Notes:

- `png`,`jpg` after decryption need `PVR unpack`
- Some `mp4` encrypted multiple times -> loop decryption
- `tmp` - bugged assets, maybe any encryption method above (example: `<patch_obb>\sound\10103\gwvFE8F.tmp` -> `mp3` file)
