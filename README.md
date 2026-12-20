# revanche-web

Webseiten zur App „Revanche!“, veröffentlicht mit GitHub Pages.

| Datei | Seite |
|---|---|
| `konto-loeschen.html` | Konto löschen (verlangt Google Play) |
| `zentrale.html` | Zentrale: Überblick, Live, Umsatz (nur mit Zugang) |

Die Dateien werden nicht von Hand geändert. Sie werden im App-Repository gebaut (`npm run build:web`, `npm run build:zentrale`) und hierher kopiert. Sie enthalten nur den öffentlichen Schlüssel von Supabase, denselben wie in der App, nie den geheimen.
