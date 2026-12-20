# Solitario

Solitario **Klondike** per Android: niente pubblicità, niente suoni, niente punteggio, niente timer. Si gioca e basta.

*Klondike solitaire for Android: no ads, no sound, no score, no timer. Just play. (English below)*

## Funzioni

- Trascina le carte, **doppio tocco** per mandarle al posto giusto, **completamento automatico**, **annulla** illimitato
- Pesca da 1 carta; la carta in cima alle pile dei semi si può riportare in basso
- Carte con effetto 3D, semi grandi, figure J, Q, K disegnate
- Pensato per lo smartphone: schermo bloccato, niente scorrimento
- **Aspetto** (icona tavolozza): colore o immagine dalla galleria per dorso, facce delle carte e sfondo
- **Nuova partita** (icona freccia circolare): due tocchi per confermare
- Animazione finale a cascata quando vinci; un tocco la salta

## Un segreto da trovare

Nell'app c'è un'area nascosta. Qualche indizio:

- Non è in un menù normale: cerca dove di solito finiscono le informazioni tecniche, in fondo alle impostazioni.
- Funziona come le opzioni sviluppatore di Android: un solo tocco non basta, serve **insistere**.
- È protetta da una password. Parti dal PIN più banale che esista, quattro cifre tutte uguali.
- Dentro puoi scegliere una tua GIF dalla galleria: comparirà alla fine di una vittoria, dopo l'animazione finale. Nessuna immagine è inclusa nell'app.

## Come si compila

Apri la cartella con Android Studio, oppure fai un push su GitHub: il workflow `.github/workflows/build.yml` compila l'APK e lo mette nelle Releases.
L'etichetta versione (in fondo al pannello Aspetto) ha il formato `v1.2.3 (7) · 18.12.26k`: versione, codice, data di compilazione, e **k** se l'APK è firmato con la chiave fissa.

Per firmare con la tua chiave, aggiungi nei segreti di GitHub (Settings → Secrets and variables → Actions) `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Senza segreti l'APK è firmato con la chiave di debug. Dettagli in `LEGGIMI.txt`.

## Licenza

[MIT](LICENSE). Progetto indipendente, scritto da zero.

---

## English

Klondike solitaire for Android, written from scratch. Drag & drop, double-tap to send a card to its foundation, auto-complete, unlimited undo, draw-1, 3D-style cards, customizable card back, faces and table (colors or gallery photos). The game is a single HTML/JS file (`app/src/main/assets/index.html`) shown in an Android WebView.

**There is a hidden menu.** Hints: it lives where technical info usually hides (bottom of the settings panel), it works like Android's developer options (keep tapping), and its password is the most boring four-digit PIN. It lets you pick your own GIF to show after a win; no image is bundled.

Build: open in Android Studio, or push to GitHub and let the workflow build the APK (signing keys come from the repository secrets listed above). License: [MIT](LICENSE).
