# mi-website-2018
Website der Medieninformatik Studiengänge am Campus Gummersbach.

## lokales Decap Interface

Lokal kann man den Dev-Mode nach der erfolgreichen Ausführung von `npm install` mit dem Befehl `npm run dev` starten. Dann lässt sich via `http://localhost:1313/admin` auch die Pflege UI für die News starten. Der Start der Dev Umgebung dauert bei mir (cn) laaaaange. Also etwas Geduld mitbringen 🥳.


## Layout-Elemente in Blog-Artikeln

Blog-Artikel (`content/blog/`) haben ein eigenes Layout: links eine Randspalte, rechts daneben die Textspalte. Überschriften, Lead, Zitate und breite Bilder ragen in die Randspalte, auf dem Handy entfällt sie. Alles wird mit normalem Markdown gesteuert:

| Element | Markdown | Ergebnis |
|---|---|---|
| Lead | erster Absatz komplett fett: `**…**` | größer, über beide Spalten |
| Zwischenüberschrift | `## …` | lila, hängt in die Randspalte |
| Bild breit | `![Alt-Text](bild.jpg "Bildunterschrift")` | über Rand- und Textspalte, Unterschrift schmal links |
| Bild in der Textspalte | wie oben, in der Zeile darunter `{.rechts}` | nur in der Textspalte |
| Zitat / Hookline | `> „Zitat“`, Leerzeile `>`, dann `> Quelle` | groß und fett, kurze Linien oben und unten, Quelle klein darunter |
| Infokasten | `> [!NOTE] Titel` und darunter `> - …` | grauer Kasten mit lila Linie, Titel optional |
| Bildnachweis | Frontmatter `bildhinweise: "Fotos: …"` | am Ende, eingerückt, mit Trennlinie |

Hinweise:

- Bilder im Text liegen im Page Bundle direkt neben der `index.md`. Bilder im Unterordner `image-overview/` erscheinen zusätzlich als Galerie unter dem Artikel.
- Die Quelle unter einem Zitat ohne Gedankenstrich schreiben.
- Den Artikel mit `## Weiterführende Links` abschließen.
- Beispiel: `content/blog/2026-10-27-reacd-it-sa/index.md`
- Umsetzung: `layouts/blog/_markup/` (Render-Hooks) und `assets/scss/molecules/mi-textblock/mi-textblock-article.scss`
