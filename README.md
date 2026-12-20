# Solitario

Klondike solitaire for Android: no ads, no sound, no score, no timer. Just play.
Solitario Klondike per Android: niente pubblicità, suoni, punteggio o timer.

- Drag & drop, double-tap to send a card to its foundation, auto-complete, unlimited undo
- Draw-1, 3D-style cards, customizable card back, faces and table (colors or gallery photos)
- The game is a single HTML/JS file (`app/src/main/assets/index.html`) shown in an Android WebView

## Build

Open the folder in Android Studio, or push to GitHub: the workflow in
`.github/workflows/build.yml` builds the APK and attaches it to a Release.
See `LEGGIMI.txt` (Italian) for details on version labels and APK signing.
Without a signing key the APK is signed with the Android debug key.

## License

[MIT](LICENSE). This is an independent project, written from scratch.
