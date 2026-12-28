# Fertige Videos

Hier liegen nur fertige, geprüfte Videos. Die früheren Videos bleiben in `warum-du-so-denkst-videos`.

## So wird abgelegt
- Ein Ordner je Kanal: `ali-clips`, `die-psyche`, `horror-stories`, `mordakte`, `trading-goat`, `ani-verse`, `one-piece`, `clip-haus`, `was-waehlst-du`
- Dateiname: kurzer Filmname mit Kleinbuchstaben und Bindestrichen, zum Beispiel `horror-stories/mama-teil1.mp4`
- Nur die Endfassung und ihr Titelbild. Keine Entwürfe, Vorschauen, Tonspuren oder Zwischenstände
- Eine Datei je Film, höchstens 95 MB, nicht in Teile zerlegt
- Nichts löschen und keine Geschichte umschreiben, sonst gehen Links kaputt

## Link für die Planung
`https://raw.githubusercontent.com/alikadhim0209-bot/fertige-videos/<ganzer Commit>/<Ordner>/<Datei>.mp4`

Immer mit dem ganzen Commit, nicht mit dem Branch-Namen. Danach kurz prüfen, ob die Größe stimmt.

## Klein klonen
`git clone --depth 1 --filter=blob:none --sparse https://github.com/alikadhim0209-bot/fertige-videos`

Jeder Chat arbeitet auf seinem eigenen Branch und lädt höchstens ein paar Mal pro Minute hoch.
