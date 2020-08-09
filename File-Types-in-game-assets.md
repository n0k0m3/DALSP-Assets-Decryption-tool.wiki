## Not encrypted

| File Types       | Notes                                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `moc, moc3, mtn` | Live2D project files                                                                                                             |
| `fnt, tff`       | Font files                                                                                                                       |
| `plist`          | `main\particles`                                                                                                                 |
| `tmx`            | `main\titledmap`                                                                                                                 |
| `wav`            | `patch\modle\bust_<char>\bust_<id>_<specchar>\modle\bust\sounds`                                                                 |
| `gif`            | `main\icon\chatEmotion`                                                                                                          |
| `spine`          | Spine version 2.1.27, some animations Project file                                                                               |
| `skel`           | Spine version 2.1.27, `skel.bytes` type, convert using [SpineConverter](https://github.com/brachna/SpineConverter2.1.27) to json |
| `path`           | Used with lua module `TFFramework.algorithm.PathFinder` for `MapParser`                                                          |
| (some) `json`    | Package `(APK/IPA)` info or SDK info                                                                                             |

## Encrypted

| Header                   | Decryption Method                    | File Types                                                                         | Status |
| ------------------------ | ------------------------------------ | ---------------------------------------------------------------------------------- | ------ |
| `F8` `8B` `2B`           | (LZ4) `decryptLZ4` then `decryptZIP` | some `png` (`RIFF WEBP` based)                                                     | No     |
| `F8` `8B` `2D` (or `3D`) | (GZIP_DEFLATE) `decryptZIP`          | `lua`, `json`, `atlas`, `jpg`(to `PVR unpack`), some light `png` (to `PVR unpack`) | Yes    |
| `FB` `1B` `9D`           | `AudioDecoderMp3::decodeToPcm`       | `mp3`, `mp4` (some `mp4` encrypted multiple times -> loop decryption)              | Yes    |

## Unknown:

None

## Notes:

`tmp` - bugged assets, maybe any encryption method above (the example is in `<patch_obb>\sound\10103\gwvFE8F.tmp` -> `mp3` file)
