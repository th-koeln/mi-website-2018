# Stilregeln für Blog-Einträge

Abgeleitet aus allen Einträgen unter `content/blog/` (2019–2026) und den
Korrekturen, die die Redaktion an neuen Einträgen vorgenommen hat. Die älteren
Einträge sind uneinheitlich. Wo sie sich widersprechen, gelten die Regeln hier.

## Die drei Textsorten

### 1. Service-Meldung

Prüfer:innenlisten, neue Prüfungsordnungen, neue Wahlpflichtfächer, Termine.

- 40–120 Wörter, sachlich und knapp.
- Ein Einleitungssatz, dann Linklisten, gegliedert nach Bachelor und Master
  (`### Bachelor` / `### Master`).
- Termine fett: „Der Kickoff ist am **Mittwoch, 09.10.2024, um 9:30 Uhr in
  Raum 3.110**.“
- Vorbilder: `2026-02-26-prueferinnenlisten-ss2026`, `2024-08-30-neue-pos`,
  `2026-09-22-infos-aus-dem-pa`.

### 2. Projektvorstellung

Studentische Projekte aus Modulen (Essentials der Medieninformatik,
Entwicklungsprojekt, Mobile Computing, UbiComp …).

- 150–500 Wörter.
- Fetter Lead-Absatz mit dem Kern in ein bis zwei Sätzen.
- Direkt danach die Einordnung ins Studium: Modul (verlinkt auf die
  Modulbeschreibung), Semester, Bachelor/Master, Zeitraum.
- Gliederung mit `##`-Überschriften entlang von Aufgabe/Problem,
  Vorgehen/Lösung, Ergebnis/Fazit. Die Überschriften dürfen konkret sein
  („Elf Ideen für Gummersbach“, „Pitch vor der Jury“) statt schematisch.
- Aufzählungen von Ideen, Funktionen oder Teams als Liste, jeder Punkt als
  ganzer Satz.
- Betreuende Lehrende nennen, gern mit einem Zitat zum Lernziel.
- Am Ende Video (`{{< youtube ID >}}`, kein iframe), Repo-Link, Quellen.
- Vorbild: `2026-11-20-stadtentwicklung-gummersbach`.

### 3. Bericht und Personalie

Veranstaltungen, Preise, Verabschiedungen, Eröffnungen.

- 200–550 Wörter, im Präteritum erzählt, warm und anschaulich.
- Fetter Lead-Absatz, danach Fließtext. Zwischenüberschriften (`##`) sind
  ausdrücklich erlaubt und bei längeren Texten sinnvoll, z. B. um Programmteile,
  Reden oder Stationen zu gliedern. Sie sollten konkret und erzählerisch sein
  („Ein Quiz statt Rede-Routine“) statt schematisch („Ablauf“).
- Konkrete Details und Anekdoten statt allgemeiner Lobesformeln.
- Zitate mit Funktion der Person: „…“, so Institutsdirektorin
  Prof. Dr. Mirjam Blümm.
- Kurzer Schluss mit leichter Pointe oder klarem Dank („Das Institut sagt
  Danke, Hans.“), nie kitschig.
- Vorbild: `2026-10-21-verabschiedung-hans-kornacher`.

## Einheitliche Regeln

### Gendern

- Doppelpunkt: Prüfer:innen, Nutzer:innen, Senior:innen, Gutachter:in.
- Wo es natürlich klingt, neutrale Formen: Studierende, Mitarbeitende,
  Lehrende.
- Paarformen nur in erzählenden Texten, wenn es flüssiger ist
  („Weggefährtinnen und Weggefährten“).
- Nie: Sternchen, Binnen-I, Schrägstrich, generisches Maskulinum
  („Studenten“), auch nicht, wenn die Quelle es verwendet.

### Anführungszeichen und Hervorhebungen

- Immer deutsche Anführungszeichen „…“, nie "…", «…» oder »…«.
- In „…“ stehen: wörtliche Zitate, Namen von Modulen, Projekten, Orten,
  Plätzen und Veranstaltungen, Werktitel.
  Beispiel: der Spielplatz „Hexenbusch“, das Modul „Essentials der
  Medieninformatik“.
- **Keine Kursivschrift** für Namen. Kursiv bleibt die Ausnahme.
- **Fett** nur für den Lead-Absatz, Termine und einzelne Schlüsselbegriffe in
  Service-Meldungen.

### Anrede und Perspektive

- Leser:innen werden gesiezt („Hier finden Sie …“).
- Der Studiengang spricht als „wir“: „unsere Master-Studierenden“, „Wir haben
  in der Akkreditierung …“.

### Personen und Institutionen

- Alle Beteiligten mit Vor- und Nachnamen, auch alle Teammitglieder.
- Lehrende mit Titel: Prof. Dr. Elisabeth Kaliva. Beim zweiten Nennen reicht
  der Nachname.
- Externe mit Funktion und korrekter Bezeichnung der Organisation, inklusive
  Rechtsform und Kürzel, wenn bekannt: „Frédéric Rippberger, Geschäftsführer
  der Entwicklungsgesellschaft Gummersbach mbH (EGG)“. Bei Zweifeln
  nachfragen.

### Ton

- Freundlich, unaufgeregt, wertschätzend. Kein Werbeton, kaum Superlative.
- Studentische Arbeit nicht verniedlichen: nicht „gebastelt“, „ein bisschen“,
  „kleine Spielerei“. Besser: „machten ihre Ideen mit kleinen Modellen
  greifbar“, „setzten ihre Ideen als klickbare Prototypen um“.
- Fachbegriffe, die im Fach englisch üblich sind, bleiben englisch (Prototyping,
  Pitch, Proof of Concept), ohne Anführungszeichen.

### Sprache und Form

- Korrekte Umlaute und ß, nie ae/oe/ue/ss als Ersatz.
- Semester ausschreiben: Wintersemester 2026/27, Sommersemester 2026.
- Datumsangaben im Text: 20.11.2026 oder 20. November 2026.
- Abschluss mit `## Weiterführende Links` als Liste mit sprechenden
  Linktexten (nicht „hier“, keine nackten URLs).
- Kein HTML, wo Markdown reicht. Kein `<br>` zum Abstandhalten.

## Layout-Elemente

Das Blog-Layout hat eine Randspalte links und eine Textspalte rechts. Diese
Elemente stehen zur Verfügung, sparsam eingesetzt (Übersicht auch in der
README, Beispiel: `content/blog/2026-10-27-reacd-it-sa/index.md`):

- **Lead:** erster Absatz komplett fett.
- **Bild breit:** `![Alt-Text](bild.jpg "Bildunterschrift")` als eigener
  Absatz. Das Bild liegt im Bundle-Root, nicht in `image-overview/`.
- **Bild in der Textspalte:** wie oben, direkt in der Zeile darunter
  `{.rechts}`.
- **Zitat oder Hookline:** `> „…“`, dann `>` und `> Quelle`. Quelle ohne
  Gedankenstrich. Höchstens eins pro Artikel.
- **Infokasten:** `> [!NOTE] Titel` mit einer kurzen Liste darunter, etwa
  für Eckdaten eines Projekts.
- Bildunterschriften als ganzer kurzer Satz, Alt-Text beschreibt, was zu
  sehen ist.

## Nicht als Vorbild nehmen

Diese älteren Einträge enthalten Fehler und taugen nicht als Muster:
- `2022-24-04-spotify-playlists`: kopierter Aquaponik-Text
- `2022-04-26-hearthem`: Bildlinks auf ein anderes Projekt
- `2021-11-03-kristian-fischer-verabschiedung`: kaputte Zeilenumbrüche
- `2024-10-26-moco-results`, `2024-09-01-smart-climb-ubicomp`: rohe
  YouTube-iframes statt Shortcode
- `2025-03-31-neues-WPF-Interkulturelle-Kompetenz`: kein Fließtext, kaputtes HTML

## Checkliste vor der Übergabe

- [ ] Textsorte passt, Länge im Rahmen
- [ ] Fetter Lead (Projektvorstellung, Bericht)
- [ ] Gendern nur mit Doppelpunkt oder neutral
- [ ] Nur „…“, Namen in Anführungszeichen statt kursiv
- [ ] Sie-Anrede, Wir-Perspektive
- [ ] Alle Namen vollständig, Titel und Organisationen korrekt
- [ ] Bei Quelle: alle Fakten drin, nichts ergänzt ohne Rückfrage, nichts 1:1
      übernommen, Zitate markiert zur Prüfung
- [ ] Kein verniedlichendes Vokabular
- [ ] Modul verlinkt (Projektvorstellung)
- [ ] `date` = Ereignisdatum, Ordnername passt dazu
- [ ] Veröffentlichungsart erfragt und im Frontmatter umgesetzt
- [ ] „Weiterführende Links“ am Ende
