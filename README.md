# revanche-web

Webseiten zur App „Revanche!“, veröffentlicht mit GitHub Pages.

| Datei | Seite |
|---|---|
| `konto-loeschen.html` | Konto löschen (verlangt Google Play) |
| `zentrale.html` | Zentrale: Überblick, Live, Umsatz, Testmodus (nur mit Zugang) |
| `spiel/` | Einladen per Link: Wer einen Link aus der App antippt, spielt hier sofort mit (`spiel/?e=<code>`) |

Die Dateien werden nicht von Hand geändert. Sie werden im App-Repository gebaut (`npm run build:web`, `npm run build:zentrale`, `npm run build:spiel` → `dist-spiel/` ganz nach `spiel/`) und hierher kopiert. Sie enthalten nur den öffentlichen Schlüssel von Supabase, denselben wie in der App, nie den geheimen.
