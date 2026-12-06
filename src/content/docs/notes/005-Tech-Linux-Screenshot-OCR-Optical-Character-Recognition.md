---
filetags: ":linux:ocr:screenshot:epubnote:"
id: d1d13ebd-d340-4ecd-99ec-608c08267a47
title: Linux Screenshot and OCR
---

## Copy On Screen Text

### Idea

Copying text into the clipboard where for one reason or another it's
otherwise not possible. Text is on screen and processed into OCR to the
clipboard.

### Commands

```shell

flameshot gui --raw \
  | tesseract stdin stdout -l eng \
  | xclip -in -selection clipboard

# flameshot :: Powerful yet simple to use screenshot software
# tesseract :: Tesseract Open Source OCR Engine
# xclip :: Command line interface to the X11 clipboard
# If you're using Wayland, substitute xclip for wl-copy:

flameshot gui --raw \
  | tesseract stdin stdout -l eng \
  | wl-copy

```

#### Flameshot Alternatives

Some [Reddit users suggested these
alternatives](https://www.reddit.com/r/linux/comments/10icyjo/fast_ocr_to_clipboard/)
to flameshot

```shell

# maim :: (make image) takes screenshots of your desktop.
# grim :: Grab images from a Wayland compositor

grim -g "$(slurp)" - \ ...

maim -s \ ...

```

## External Links

- [Fast OCR to
  clipboard](https://willbush.dev/blog/fast-ocr-to-clipboard/)
