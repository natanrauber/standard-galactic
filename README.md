# Standard Galactic

Desktop app that converts text to and from the Standard Galactic Alphabet —
the rune-like alphabet used in Minecraft's enchanting table.

Type text in the input field and use **Encode** to convert English to
Standard Galactic, or **Decode** to convert it back. The output can be copied
to the clipboard with **Copy** or cleared with **Clear**.

## Requirements

- Windows (the app uses `windll`/`DwmSetWindowAttribute` for the window
  styling and `icon.ico` for the window icon)
- Python 3
- The `clipboard` package (see `requirements.txt`)

## Run

```sh
python -m pip install -r requirements.txt
python main.py
```

## Build

A PyInstaller spec (`standard_galactic.spec`) is included for building a
standalone executable:

```sh
pyinstaller standard_galactic.spec
```
