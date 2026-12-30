<img src="screenshots/icon-512.png" width="96" alt="">

# Engraver

Type LilyPond, get an engraved score on the screen and a PDF beside the file. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 11 or later.

| | | | |
|---|---|---|---|
| ![A folder of scores](screenshots/1-files.png) | ![The LilyPond source](screenshots/2-source.png) | ![The engraved score](screenshots/3-score.png) | ![Held sideways](screenshots/4-sideways.png) |

## Features

- **On the device:** LilyPond runs on the phone, with no server.
- **Your folder:** keep `.ly` files in a folder you pick, with includes followed.
- **Read and hear:** view the score full screen, and play it if it has a `\midi` block.
- **Sideways:** the source and the score sit side by side.
- **Editing:** undo, redo and re-indent.
- **Share in:** text or a `.ly` file from another app becomes a new score.
- **PDF:** print it or open it in another app.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- LilyPond runs the Scheme a score carries, so open only scores you trust.

## Install

Download [josho.apk](https://github.com/wanderwildwood/josho/releases/latest/download/josho.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission, and no permissions at all. Your scores stay in the folder you pick. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleArm64Debug
```

Build the bundled LilyPond first, as [build/README.md](build/README.md) says. Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Runs LilyPond (GPL-3.0-or-later); most of its libraries are LGPL or permissive, with sources in [SOURCES.md](SOURCES.md). Fonts: Emmentaler (SIL OFL 1.1) and TeX Gyre (GUST Font License). Re-indent is a port of python-ly's indenter and works the way Frescobaldi does. Thanks to [zyny](https://forum.mudita.com/u/zyny) on the Mudita forum, whose request started this app.

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
