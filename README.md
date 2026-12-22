# System 6x6

A password generator that runs entirely in your browser. Nothing is sent anywhere, and it works offline once installed.

**Open the app: https://n4z4r0v.github.io/SYSTEM6X6/**

You remember one secret key. The app turns it, together with a website and a login, into a strong password. The same input always gives the same password, so there is no password database to store, sync or leak.

- One secret key for all your websites
- Passwords of 8–64 characters, with or without symbols
- **Copy note** / **Paste note** to restore a password from your notes app
- Installable on phone and desktop, works offline
- No server, no account, nothing saved on the device

## How to use

1. Enter your **secret key**. Make it long, for example several unrelated words.
2. Enter the **website**, such as `google.com`, and your **login or email** if you have one.
3. Press **Generate & Copy**.

The same key, website and options always give the same password, on any device. `https://www.Google.com/login` and `google.com` count as the same website.

**Copy note** copies one line of JSON with the website, login and options, so you can keep it in a notes app:

```json
{"site":"google.com","login":"name@gmail.com","length":16,"symbols":true,"version":1}
```

Later, paste it into **Paste note**: the fields are filled in and, if the key is entered, the password is generated. The note contains no key and no password. Never store the key next to it.

**Options:** length (8–64, default 16), symbols on/off, and version (raise it to get a new password for a site).

## Keep in mind

- A forgotten key cannot be recovered.
- Anyone who learns your key can recreate your passwords. A short or common key can be guessed from one leaked password.
- The app stores nothing: no key, passwords, websites or logins. You enter the key each time.

## How it works

PBKDF2-SHA256 (600,000 iterations) over your key, salted with the website, login, length, symbol setting and version.

## Install

- **Android / desktop Chrome or Edge:** press **Install app**, or use the browser menu.
- **iPhone / iPad (Safari):** Share → Add to Home Screen.

## Hosting

Static files only. On GitHub: **Settings → Pages → Deploy from a branch → `main` / root**. Installation requires HTTPS (GitHub Pages provides it) or `localhost`.
