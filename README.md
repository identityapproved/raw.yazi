<div align="center">
  <img src="https://github.com/sxyazi/yazi/blob/main/assets/logo.png?raw=true" alt="Yazi logo" width="20%">
</div>

<h3 align="center">
	RAW photo previews for <a href="https://github.com/sxyazi/yazi">Yazi</a>
</h3>

<p align="center"><em>shows the JPEG your camera already put inside the RAW, no demosaic</em></p>

## (ง •̀\_•́)ง Installation

```sh
ya pkg add identityapproved/raw
```

Needs [`exiftool`](https://exiftool.org) and [ImageMagick](https://imagemagick.org) 7 (`magick`) on your `PATH`.

## ( ･ω･)☞ Usage

Add this to your `yazi.toml`:

```toml
[plugin]
prepend_previewers = [
	{ mime = "image/x-canon-cr2", run = "raw" },
	{ url = "*.{cr2,cr3,nef,arw,raf,orf,rw2,dng}", run = "raw" },
]
prepend_preloaders = [
	{ mime = "image/x-canon-cr2", run = "raw" },
	{ url = "*.{cr2,cr3,nef,arw,raf,orf,rw2,dng}", run = "raw" },
]
```

If you already have a `[plugin]` section, add the rules to it instead of pasting a second one.

It reads the `PreviewImage` tag, turns it by the RAW's `Orientation` and caches the result. Files without that tag show an error instead of a picture. I only tested it with CR2 on Yazi 26.9.1, so other formats may or may not work. To check yours:

```sh
exiftool -PreviewImage photo.nef
```

No output means no preview.

## ヾ(ᵕoᵕ)ﾉ License

MIT, check the [LICENSE](LICENSE) file for more details.
