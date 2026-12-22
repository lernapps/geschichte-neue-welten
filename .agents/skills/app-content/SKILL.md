---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Neue Welten: Renaissance, Buchdruck und Entdeckungen“ (Epic Geschichte, Issue lernapps/apps#512), Strang `geschichte/fruehe-neuzeit`. Sprachen: Deutsch (einfache Sprache, „du“) und Englisch (plain English, „you“).

## Curriculum

Lernlandkarte Geschichte (https://lernapps.net/apps/map/geschichte.json), Strang „Frühe Neuzeit“. Keine Klassenstufe in Titeln und Texten (Themen liegen je Bundesland in anderen Jahren). Orientierung: Lehrpläne HE, BY, NW laut `.vibe/research-geschichte.md` in lernapps/apps; nicht erforderlich. Die App folgt der Lernlandkarte.

## Competencies

Kapitel 1 `der-mensch-im-mittelpunkt`: `renaissance-und-humanismus` (Seite renaissance-und-humanismus), `kunst-und-wissenschaft-der-renaissance` (kunst-und-wissenschaft), `buchdruck` (buchdruck). Recap `wiederholung`: erbe-der-antike, glaube-im-mittelalter.
Kapitel 2 `fahrten-ins-unbekannte`: `entdeckungsfahrten` (entdeckungsfahrten), `eroberung-amerikas` (eroberung-amerikas). Recap: handel-mit-asien-und-afrika.
Kapitel 3 `geld-und-welthandel`: `fugger` (fugger), `welthandel` (welthandel). Recap: hanse-und-fernhandel.
Übungs-ids stehen in den Seiten (z. B. `bild-unterschied`, `urteil-belege`, `urteil-art`).

## Content structure

Abschnitts-ids: `einstieg` (Ziel in Kinderworten, bei der ersten Seite eines Kapitels die Leitfrage und die `ZeitstrahlAnzeige`, Karte oder Bild), `erklaerung` (kurzer Text, Definitionen), `quelle` (Zitat mit Quellenkärtchen als `table`, `rowHeaders`, Zeilen Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?), `uebung` (Pflichtübungen), `heute` (Gegenwartsbezug), `urteil` (am Kapitelende: Belege als `multiple-choice`, Urteil als `single-choice`, dieselbe Leitfrage wie am Anfang). Seiten um 400 Wörter Text; deutlich längere kürzen oder klarer teilen. `ordering` ohne Zahl in den Optionen.

## Components

Jede Komponente sieht überall gleich aus. Erklärt wird sie nur auf der Seite der Einführung; spätere Seiten nennen nur die Aufgabe.

- `ZeitstrahlAnzeige`: eingeführt in renaissance-und-humanismus; Bedienung: keine (nur lesen); Begriffe: „Zeitstrahl“, „Ausschnitt“, „Eingetragen:“, ≈ = verkürzt; Beschriftungen: `texte` wie auf den anderen Seiten; Ereignisse nur, wenn die Seite sie erklärt.
- `KarteAnzeige`: eingeführt in entdeckungsfahrten; Bedienung: Knopf für den „Zeitpunkt“ wählen (nicht „Stand“), Satz, Legende und Orte lesen; Begriffe: „Karte“, „Zeitpunkt“, „Legende“, „neu“ (dicker Rand = gegenüber dem Zeitpunkt davor neu); Beschriftungen: `neuLegende` = neu/new; Orte nur, wenn Text oder Satz sie nennt.
- Schaubild `labelled-figure` (`weltbild.svg`): eingeführt in kunst-und-wissenschaft; Bedienung: keine; Begriffe: „Schaubild“, Bahnen, Sonne gelb, Erde blau; Beschriftungen: Marken 1 und 2 unter dem Bild.
- Lebenslauf-Liste (`timeline`-Block): eingeführt in fugger (einzige Seite); Bedienung: keine; Begriffe: „Übersicht“; Beschriftungen: Jahr und ein Satz.
- Quellenkärtchen (`table`): eingeführt in renaissance-und-humanismus; Bedienung: keine; Zeilen: Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?; Titel „Quellenkärtchen zu …“; jede Seite erklärt „Überrest“ und „Tradition“ in einem Satz davor.

## Terminology

Begriffe einmal im Glossar (`definition`), beim ersten Vorkommen pro Seite kurz erklärt: Renaissance, Humanismus, Weltbild, Buchdruck, Flugblatt, Gewürze, Seeweg, Kredit, Bergbau, Dreieckshandel. Jahreszahlen „1492“, „um 1450“; Jahrhunderte „16. Jahrhundert“. Figuren tragen die Marke „erfunden“ oder „echt“; echte Menschen sprechen nur mit Worten aus Quellen (eigene Übersetzung, gekennzeichnet).

## Exercise patterns

Quellenkärtchen lesen (`single-choice` zur Quelle), Zuordnen (`matching`, auch Stimmen und Sichten), Reihenfolge (`ordering`, keine Zahlen), Ursachen und Folgen (`multiple-choice`), Jahre rechnen (`number` mit `mistakes`), Urteil mit Belegen. Beispiel: `src/fahrten-ins-unbekannte/eroberung-amerikas.yaml`, ids `stimmen`, `siegursachen`, `urteil-nutzen`.

## Figures

Karten: `KarteAnzeige` (G-02) mit `src/data/welt-grundkarte.yaml` (Natural Earth via world-atlas, ganze Welt, Plattkarte x = (Länge + 180) · 2,7778, y = (84 − Breite) · 2,2), `welt-gebiete.yaml` (Gebiete und Wege), `welt-orte.yaml`. Wege sind schmale Bänder (`meer: true`, Erweiterung des Feldes `Gebiet`: nicht auf das Land beschnitten). Zeitstrahl: `ZeitstrahlAnzeige` (G-01) mit `abschnitt`, `ereignisse`. Bilder in `src/images/`: historische Gemälde, Drucke und Karten als Originale (gemeinfrei, Nachweis aus `vorgaben/bilder/geschichte-neue-welten/nachweis.yaml`): `masaccio-trinitaet`, `mona-lisa`, `buchdrucker-amman-1568`, `gutenberg-bibel` (CC-BY-SA-2.0, Urheber genannt), `hereford-mappa-mundi`, `fugger-duerer`, `brookes-1788`, `madonna-goldgrund-sano-di-pietro-1450` (CC0), `pico-della-mirandola-stimmer-1589`, `kopernikanisches-weltsystem-fuessli-1732` (spätere Darstellung), `waldseemueller-1507`, `equiano-frontispiz-1789-ausgabe-1794`, jeweils als `figure` mit `source`, `author`, `licence`. Keine gezeichnete Figur als historische Person (Nachtrag 4). Eigene SVG nur für Schaubilder: `weltbild.svg`, beschriftet über `labelled-figure`.

## Sources

Eigene Übersetzungen oder Nacherzählungen, sinngemäß und gekennzeichnet: Pico della Mirandola 1486, Kopernikus 1543, Cortés 1520, Florentiner Codex Buch 12, Fugger-Brief 1523, Equiano 1789. Fakten aus Fachliteratur; Zitate und Zahlen (verschleppte Menschen, Fuggerei-Miete) sind sinngemäß und vor Veröffentlichung fachlich gegenzulesen.

## Adding a chapter or round

1. Kompetenz in der Lernlandkarte wählen. 2. Ordner `src/<kapitel>/` mit `chapter.yaml`, Seiten und, falls nötig, einer `wiederholung` (recap). 3. Kapitel in `src/app.yaml` eintragen. 4. Abschnitte wie oben, Quelle mit Kärtchen, Übungen aus den Mustern, Deutsch und Englisch. 5. Karten: Gebiete und Orte in `src/data/welt-*.yaml` ergänzen. 6. `npx vp check --fix`, `npx --no -- lernapps check`, Commit.

## Rules learned from mistakes

- Eine Übung zielt nur auf Fehler, die die Seite (oder eine frühere) vorher erklärt hat; Merkkästen stehen vor der Übung.

- Wege auf dem Meer brauchen `meer: true`, sonst beschneidet die Karte sie auf das Land.
- Mehr als vier Textblöcke hintereinander (auch Definitionen) meldet `explainer-text-load`; eine Karte, ein Bild oder eine Übung dazwischen setzen.
- Eine Datei in `src/data/`, die keine Seite nutzt, bricht den Build.
- Sprache (Nachtrag 6): Wolf Schneider; Zusammenhänge und Motive ausschreiben, ein Gedanke je Absatz; vor Tabelle, Karte, Schaubild und Zeitstrahl ein Satz, welche Frage sie beantworten; „Darstellung“ nur neben einer Quelle.
- Quellenkärtchen, ein Test für alle Kapitel: „Überrest“ entstand für Menschen von damals (Brief, Rechnung), „Tradition“ sollte Späteren berichten (Chronik, Lebensgeschichte).
- Einfachwahl mischt die App nicht: die richtige Option steht an wechselnden Stellen. Keine reine Rechenaufgabe, keine absurden Ablenker.
- Kapitel mit mehreren Gruppen und eigenen Interessen (2 und 3) enden mit einer offenen Aufgabe (Lage und Motive, mit Musterantwort und `scope`). Deshalb hat jede Seite `scope` und `app.yaml` `scope.out`.
- Die Textmenge liegt auf einigen Seiten über 350 Wörtern (Hinweis `explainer-text-load`), weil die Zusammenhänge ausgeschrieben sind.
