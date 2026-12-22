# System 6x6

A password generator that runs entirely in your browser. Nothing is sent anywhere, and it works offline once installed.

## How to use

1. Enter your **personal key**. It shuffles the 6x6 grid and the symbols, so your passwords differ from other users'. Leave it empty to use the base variant.
2. Enter **Source A**, **Source B** and an optional **Offset** (-9 to +9).
3. Press **Generate**. Hold the result to reveal it, tap to copy.

The same key, sources and offset always give the same password. The key cannot be recovered if you forget it. Spaces at the start and end of the key are ignored; upper and lower case matter.

"Remember on this device" stores the key unencrypted in the browser. Use it only on your own device.

## Install

- **Android / desktop Chrome or Edge:** press **Install app**, or use the browser menu.
- **iPhone / iPad (Safari):** Share → Add to Home Screen.

## Limitations

Passwords are built from letter and digit counts of the sources, not from their exact text, so different sources can produce the same password. This is not a replacement for a password manager with random passwords, especially for important accounts.

## Hosting

Static files only. On GitHub: **Settings → Pages → Deploy from a branch → `main` / root**. Installation requires HTTPS (GitHub Pages provides it) or `localhost`.
