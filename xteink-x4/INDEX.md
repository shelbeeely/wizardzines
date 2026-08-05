# xteink-x4

`.xtc` versions of the 6 free zines, converted for the
[Xteink X4](https://www.xteink.com/products/xteink-x4) e-reader (4.3",
480x800, grayscale e-ink). Each PDF is rendered page-by-page, resized to fit
the screen, and Floyd-Steinberg dithered to 4-level grayscale — the same
content as the PDFs, just prepped for the device's native format. Copy the
files straight onto the reader over USB or Wi-Fi.

Built with [xtctool](https://github.com/chazeon/xtctool) using this config:

```toml
[output]
width = 480
height = 800
format = "xth"
resample_method = "LANCZOS"

[pdf]
resolution = 200

[xth]
threshold1 = 85
threshold2 = 170
threshold3 = 255
dither = true
dither_strength = 0.8
```

To regenerate (or convert one of the paid zines yourself, if you own a copy):

```bash
pip install -e "git+https://github.com/chazeon/xtctool#egg=xtctool[markdown,performance]"
xtctool convert some-zine.pdf -o some-zine.xtc -c config.toml
```
