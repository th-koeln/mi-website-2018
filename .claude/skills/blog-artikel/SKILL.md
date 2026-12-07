---
name: blog-artikel
description: Schreibt einen neuen Blog-Eintrag (News) für die Medieninformatik-Website im Hausstil, von der Rückfrage über Bilder und Build bis zur Veröffentlichung. Nutzen, wenn ein Blog-Eintrag, eine News, ein Bericht, eine Projektvorstellung oder eine Service-Meldung für content/blog/ geschrieben oder aus einer Quelle (Pressetext, Zeitungsartikel, Notizen) umgeschrieben werden soll.
---

# Blog-Eintrag schreiben

Dieser Skill führt durch einen neuen Eintrag unter `content/blog/`. Die Stilregeln
stehen in [references/stil.md](references/stil.md). Lies sie vor dem Schreiben
vollständig. AGENTS.md gilt zusätzlich und hat Vorrang.

Grundsatz: Was unklar ist, wird gefragt, nicht geraten. Das gilt für Inhalte,
Namen, Bilder und vor allem für die Veröffentlichung.

## 1. Rückfragen vor dem Schreiben

Kläre diese Punkte, bevor du eine Zeile Text schreibst. Was sich aus der Anfrage
oder der Quelle schon eindeutig ergibt, nicht noch einmal fragen. Den Rest
gebündelt mit AskUserQuestion stellen (höchstens 4 Fragen pro Aufruf).

1. **Thema und Quelle:** Worum geht es? Gibt es eine Quelle (URL, Pressetext,
   Notizen, Mail)? Bei einer Quelle gilt Abschnitt 2.
2. **Textsorte:** Service-Meldung, Projektvorstellung oder Bericht/Personalie
   (siehe stil.md). Einen Vorschlag machen, den die Nutzer:in bestätigt.
3. **Autor:in:** Wer steht im Feld `autor`?
4. **Datum:** Datum des **Ereignisses** (Projektvorstellung, Feier, Beschluss),
   nicht das heutige Datum. Daraus entstehen `date` und der Ordnername.
   Unbedingt vor dem ersten Push klären (siehe Abschnitt 7).
5. **Veröffentlichung:** Immer fragen, nie annehmen. Optionen:
   - **Nur Entwurf:** bleibt lokal, kein Commit.
   - **Preview:** live nur über den direkten Link, nicht in /blog/ und nicht
     auf der Startseite (`build: list: never`). Typisch zur Abstimmung mit
     Beteiligten.
   - **Blog-Übersicht:** erscheint in /blog/, nicht auf der Startseite.
   - **Blog-Übersicht und Startseite:** zusätzlich `startseite: true`.
6. **Bilder:** Liegen sie in `_stuff/_input/`, auch in Unterordnern? Welches
   ist der Teaser? (siehe Abschnitt 3)
7. **Modulbezug:** Bei Projektvorstellungen das Modul mit der exakten
   Bezeichnung erfragen, die genannt werden soll. Die Modulbeschreibung zum
   Verlinken in `content/study/bachelor/studienverlaufsplan/_index.md` bzw.
   den Modulhandbüchern suchen. Modulnamen nie aus eigenem Wissen ergänzen,
   Bezeichnungen können sich geändert haben.

Weitere Rückfragen, sobald sie beim Schreiben auftauchen, etwa zur genauen
Bezeichnung von Institutionen (z. B. „Entwicklungsgesellschaft Gummersbach mbH
(EGG)“) oder wenn die Quelle widersprüchlich ist.

## 2. Arbeiten mit einer Quelle

- **Inhaltlich treu:** Alle Fakten der Quelle übernehmen, nichts weglassen,
  nichts hinzufügen. Ergänzungen (z. B. Modulname, Link) nur nach Rückfrage.
- **Eigene Worte:** Umformulieren und in den Hausstil bringen, keine Sätze
  oder Absätze 1:1 übernehmen. Die Überschrift ebenfalls eigenständig
  formulieren, ein bekanntes Muster wie „Was geht in …?“ ist erlaubt.
- **Zitate:** Wörtlich nur, was nachweislich wörtlich in der Quelle steht.
  Konntest du die Quelle nicht im Wortlaut lesen, kurze Zitate verwenden, den
  Rest in indirekte Rede (Konjunktiv) setzen und die Nutzer:in bitten, die
  Zitate mit dem Original abzugleichen.
- **Fehler der Quelle** (falsche Kürzel, generisches Maskulinum wie
  „Studenten“) nicht übernehmen. Korrigieren und in der Übergabe erwähnen.
- **Quellenlink:** Unter „Weiterführende Links“ auf die Quelle verweisen.
  In der Übergabe darauf hinweisen, dass er entfernt werden kann.

Externe Seiten über den Agent `web-fetch` lesen. Ein Zeitungsartikel kommt
dort meist nur als Zusammenfassung mit kurzen Zitaten zurück. Das reicht für
die Umformulierung, siehe aber den Punkt „Zitate“.

## 3. Bilder

1. Bilder liegen in `_stuff/_input/`, oft in Unterordnern. Abmessungen mit
   `sips -g pixelWidth -g pixelHeight` prüfen.
2. Zum Ansehen verkleinerte Vorschauen ins Scratchpad der Session schreiben
   (`sips -Z 700 <bild> --out <scratchpad>/thumbs/<bild>`) und mit Read
   betrachten. Originale (oft 5 MB) nicht direkt lesen.
3. Teaser vorschlagen (Menschen und Inhalt auf einen Blick, Querformat), aber
   **die Nutzer:in entscheiden lassen**.
4. Bilder **verschieben, nicht kopieren**:
   - Teaser in den Bundle-Root: `teaser-<sprechender-name>.jpg`.
   - Bilder, die im Text stehen sollen, ebenfalls in den Bundle-Root und im
     Markdown einbinden (siehe „Layout-Elemente“ in stil.md).
   - Alle weiteren nach `image-overview/`. Daraus baut
     `organisms/mi-image-overview` automatisch eine Galerie mit Lightbox,
     darunter steht `bildhinweise`.
   - Namen: Kleinbuchstaben, ohne Umlaute und Leerzeichen, mit Slug-Präfix und
     Bildnummer, damit die Reihenfolge erhalten bleibt, z. B.
     `stadtentwicklung-0693-modell-jugendtreff.jpg`. Was auf dem Bild nicht
     sicher erkennbar ist (z. B. ob jemand zur Jury gehört), neutral benennen.
5. Leere Unterordner in `_stuff/_input/` entfernen. `.gitkeep` bleibt.
6. Bildnachweis in `bildhinweise`, z. B. „Fotos: TH Köln Campus Gummersbach“.
   Bei Unklarheit nachfragen.

Vorbild für die Struktur: `content/blog/2026-10-21-verabschiedung-hans-kornacher/`.

## 4. Bundle und Frontmatter

Ordner: `content/blog/JJJJ-MM-TT-<slug>/index.md`, Datum = Ereignisdatum.
Der Ordnername ist zugleich die URL (es gibt keine `permalinks`).

```yaml
---
date: "2026-11-20T10:00:00+01:00"   # Ereignisdatum, MEZ +01:00 / MESZ +02:00
title: "…"
autor: Vorname Nachname
linkTitle: "…"                      # Kurzform für Navigation und Teaser
bildhinweise: "Fotos: …"            # nur mit Bildern
# Je nach Veröffentlichung (Abschnitt 1, Punkt 5):
build:                              # nur bei „Preview“
  list: never
startseite: true                    # nur bei „Blog-Übersicht und Startseite“
---
```

Für den Blog gibt es keine Decap-Collection, zusätzliche Felder sind also
unproblematisch.

## 5. Schreiben

Nach [references/stil.md](references/stil.md). Vor der Übergabe die Checkliste
am Ende von stil.md durchgehen.

## 6. Prüfen

1. `hugo version` muss **mindestens 0.168** sein. Ältere Versionen
   (z. B. 0.115) bauen zwar ohne ERROR, rendern aber fast alle Seiten leer,
   weil die Layouts ohne `_default/` liegen. Dann abbrechen und auf
   `brew upgrade hugo` hinweisen.
2. `hugo --cleanDestinationDir` muss ohne ERROR laufen. Die WARN-Ausgaben mit
   dem Stand ohne neuen Artikel vergleichen, es dürfen keine neuen dazukommen.
   Zurzeit gibt es 6 bekannte Warnungen (Dart Sass, IsSet, fehlende
   JSON-Layouts).
3. Im Output prüfen:
   - `public/blog/<ordner>/index.html` hat realistischen Umfang (>10 KB).
   - Hero vorhanden, Galerie mit der erwarteten Anzahl
     `o-mi-image-overview__item`, Bildhinweis sichtbar.
   - **Preview:** `grep -rl "<ordner>" public` darf nur Dateien im eigenen
     Ordner liefern (nicht in /blog/, JSON-Feeds oder der Sitemap).
   - **Blog-Übersicht:** Der Artikel taucht in `public/blog/index.html` auf.
4. Läuft ein Dev-Server (`lsof -nP -iTCP:1313 -sTCP:LISTEN`), die lokale URL
   nennen: `http://localhost:1313/blog/<ordner>/`. Keinen zweiten Server
   starten.

## 7. Übergabe, Commit und Push

Übergabe an die Nutzer:in:
- Pfad zur Datei, gewählte Veröffentlichungsart, lokale URL.
- Offene Prüfpunkte: Zitate, korrigierte Fehler der Quelle, ergänzte
  Informationen, Quellenlink.
- Dann fragen, ob committet und gepusht werden soll. **Jeder Push auf
  `master` geht sofort live.** Ohne ausdrückliches Ja wird nichts committet.
  Eine Zustimmung gilt nur für diesen einen Push, Korrekturen danach brauchen
  ein neues Ja.

Nach einem Ja:
1. Nur das Bundle stagen (`git add content/blog/<ordner>`). Bei Umbenennungen
   per `git mv` den alten Pfad nicht erneut adden.
2. Commit-Nachricht: Conventional Commit, auf Deutsch im Imperativ, als ganzer
   Satz, z. B. `feat(blog): Füge den Artikel über … hinzu.` bzw. für
   Korrekturen `fix(blog): …`. Die Attribution-Zeile laut System-Hinweis
   anhängen.
3. `git push origin master`.
4. Den Deploy-Lauf über den Commit-SHA finden, nicht über `--branch`, das hat
   sich als unzuverlässig erwiesen:
   `gh run list --limit 5 --json databaseId,headSha` → `gh run watch <id> --exit-status`.
5. Live prüfen: `curl` auf
   `https://www.medieninformatik.th-koeln.de/blog/<ordner>/` (200), bei
   Preview zusätzlich, dass /blog/ den Artikel nicht enthält.
6. Die Live-URL nennen.

### Wichtig: Ordner nach dem ersten Push nicht mehr umbenennen

Das Deployment kopiert per `rsync` **ohne `--delete`**. Wird der Ordner (und
damit die URL) nach dem ersten Push geändert, bleibt die alte Fassung unter
der alten URL öffentlich erreichbar, bis jemand sie auf dem Server löscht.
Deshalb Datum und Slug vor dem ersten Push festzurren. Muss doch umbenannt
werden: vorher fragen und auf die verwaiste alte URL hinweisen.

## 8. Später veröffentlichen

Wenn eine Preview freigegeben wird:
- In die Blog-Übersicht: `build:` und `list: never` entfernen.
- Zusätzlich auf die Startseite: `startseite: true` setzen.
- `date` nicht auf das Freigabedatum ändern. Es bleibt das Ereignisdatum.
- Dann wieder Abschnitt 6 und 7.
