# Masela Games web hub

A standalone, dependency-free static landing page for the Masela Games catalog. It links players to [@maselagames_bot](https://t.me/maselagames_bot) in Telegram and can be extended with more game cards as they are released. It does not change or replace the existing Rust bot.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000 --directory platform
```

Then open <http://localhost:8000>.

The site consists of `index.html` and `styles.css`. It can be hosted by any static web host; no build step or runtime is required.
