# Changelog

Alle nennenswerten Änderungen an der App, neueste Version oben.
Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionsnummern
nach [Semantic Versioning](https://semver.org/lang/de/). Bis 1.8 hatten die
Versionen nur zwei Stellen, ab 1.8.1 immer drei.

## [Unreleased]

## [1.11.2] - 2026-12-17

### Geändert
- Offene Gebühren sind übersichtlicher: Jeder Posten steht als eigene Karte
  mit Symbol und Medienart, Titel, Grund und Frist in eigenen Zeilen und dem
  Betrag rechts. Die Summen stehen darunter, wie bei einer Rechnung. Die
  Spalte „Ausgewählt“ von der Website fällt weg.

## [1.11.1] - 2026-10-30

### Geändert
- Erinnerungen sind jetzt kurz und auf einen Blick lesbar: wie dringend und wie
  viele Medien (z.B. „Rückgabe morgen · 2 Medien“), beim Ausweis mit Vornamen
  („Erikas Ausweis läuft ab · in 14 Tagen“), damit bei mehreren Ausweisen klar
  ist, wessen gemeint ist. Bei einem Medium steht sein Titel da, bei mehreren
  aufgeklappt alle Titel mit Frist („morgen: …“). Wer auf dem Sperrbildschirm
  vertrauliche Inhalte ausblendet, sieht dort keine Buchtitel.
- Die Warnung vor dem Ablauf des Ausweises hat einen eigenen
  Benachrichtigungskanal „Ausweis-Ablauf“ und lässt sich in den
  Android-Einstellungen getrennt von den Rückgabe-Erinnerungen abschalten.
- Erinnerungen gelten für Android als Erinnerung (z.B. im Nicht-stören-Modus)
  und klingeln nicht erneut, wenn sie nur aktualisiert werden.

## [1.11.0] - 2026-10-30

### Neu
- Abholbereit, Vorgemerkt und Merkliste zeigen ihre Medien als Karten wie bei
  den Ausleihen: mit Cover, Medienart, Titel und Verfasser. Antippen öffnet
  den Titel im Katalog.
- Die Ausweis-Karte zeigt die Ausweisnummer als Barcode (Code 39, wie auf dem
  Ausweis gedruckt), zum Vorzeigen an Theke oder Selbstverbuchung.
- Datenschutzerklärung, verlinkt im Anmeldebildschirm und unter „Über die App“;
  dort steht jetzt auch das Impressum.

### Geändert
- Von der Merkliste entfernt man Titel jetzt über „Entfernen“ in der Karte
  des Titels.
- Die App ist auf Android 16 ausgerichtet (targetSdk 36), wie es Google Play
  verlangt.

## [1.10.5] - 2026-10-20

### Geändert
- Die Anmeldung findet die Felder des Login-Formulars über ihre Namensendung
  statt über feste Namen. Für die Stadtbücherei Bergisch Gladbach ändert sich
  nichts; die Anmeldung ist aber robuster gegen Umbauten der Seite und ein
  erster Schritt, die App auch für andere Bibliotheken mit OCLC OPEN nutzbar
  zu machen.

## [1.10.4] - 2026-10-19

### Sicherheit
- Die App sendet Formulare – und damit Ausweisnummer und Passwort – nur noch
  verschlüsselt an stadtbuecherei-gl.de, auch wenn eine (manipulierte) Seite
  ein anderes Ziel angäbe.
- Weiterleitungen von https auf http werden nicht mehr befolgt.
- Unverschlüsselte Verbindungen (http) sind in der App ausdrücklich gesperrt,
  auch auf Android 8, wo das System sie noch nicht von sich aus blockiert.

### Dokumentation
- Neue README-Screenshots, die die farbigen Symbole aller Karten zeigen.

## [1.10.3] - 2026-10-19

### Geändert
- Jede Karte und jede Medienart hat ein Symbol in eigener Farbe. Die Palette
  mit zehn Farben (Limette, Himbeere, Graugrün, Mint, Koralle, Senf, Petrol,
  Ozeanblau, Lavendel, Pflaume) ist im hellen wie im dunklen Design gut
  sichtbar – vorher hoben sich die Symbole im hellen Design kaum ab.
- Die Karten unter der Übersicht stehen als zusammenhängende Liste: eng
  gestapelt, außen stark und innen leicht gerundet.
- Öffnungszeiten: die nächste Öffnung bzw. „bis …“ steht unter dem Etikett.
- Medien ohne Cover zeigen das Symbol ihrer Medienart in deren Farbe.

## [1.10.2] - 2026-10-19

### Geändert
- Dunkles Design (ohne dynamische Farben) kontrastreicher: fast schwarzer
  Hintergrund, hellere Schrift und Akzente.
- Übersicht: „Ausgeliehen“ und „Offene Gebühren“ entfallen – beides steht in
  den Karten darunter. Der Hinweis zum Ablauf des Ausweises steht unter der
  nächsten Rückgabe, mit Symbol im selben Stil wie die Bücherei.
- Die Symbole der Karten sind größer und sitzen in einer runden
  Expressive-Form.

### Behoben
- Medien ohne Cover (z.B. Tonies, die keine ISBN haben) zeigen statt eines
  leeren grauen Kastens das Symbol ihrer Medienart.

## [1.10.1] - 2026-10-19

### Neu
- Einstellung „Leere Karten ausblenden“ (Standard an): ausgeschaltet zeigt die
  App Abholbereit, Vorgemerkt und Merkliste auch dann, wenn sie leer sind.

### Geändert
- Übersicht neu aufgebaut: die nächste Rückgabe steht groß in einem eigenen,
  farbig getönten Feld; Anzahl der Ausleihen und offene Gebühren stehen
  klein in einer Zeile darunter.
- Öffnungsstatus als farbiges Etikett mit der nächsten Öffnung daneben
  („● Geschlossen  Öffnet heute 12:00“) – kürzer und ohne Umbruch mitten im Satz.
- Öffnungszeiten: geteilte Zeiten (Paffrath) stehen untereinander, der heutige
  Tag ist samt Zeiten hervorgehoben.
- Schrift nach Material 3 Expressive: Hervorhebungen nutzen die betonten
  Schriftstile.
- Leere Karten starten zugeklappt.
- Neue Screenshots in der README.

## [1.10.0] - 2026-10-19

### Neu
- Einstellungen → Darstellung: Hell, Dunkel oder wie das System.
- Schalter „Dynamische Farben“ (ab Android 12): an passt sich die App wie
  bisher den Farben des Hintergrundbilds an, aus nutzt sie ihre eigenen grünen
  Farben.
- Die Karte „Öffnungszeiten“ nennt, auf welchem Stand die Zeiten sind.

### Geändert
- Neues Design nach Material 3 Expressive: lebendigere Bewegungen, Buttons
  verformen sich beim Antippen, neue Ladeanzeige beim Aktualisieren.
- Das eigene Farbschema ist vollständig ausgearbeitet; Kartenflächen und
  Umrisse passen jetzt zum Grün der App.
- Orange und Gelb der Fristen-Ampel sind im hellen Design kräftiger und
  besser lesbar.

## [1.9.1] - 2026-10-17

### Neu
- In den Einstellungen lässt sich wählen, welche Bücherei oben in der
  Übersicht steht: Forum (Standard), Bensberg oder Paffrath.

### Geändert
- Übersicht: Der Name der Bücherei steht in einer eigenen Zeile, darunter ob
  sie geöffnet hat und bis wann bzw. wann sie wieder öffnet.

## [1.9.0] - 2026-10-17

### Neu
- Oben in der Übersicht steht, ob die Stadtbücherei im Forum gerade geöffnet
  hat und bis wann, bzw. wann sie wieder öffnet. Der Status wird beim Öffnen
  der App bestimmt; gesetzliche Feiertage in NRW sind berücksichtigt.
- Karte „Öffnungszeiten“ mit den Zeiten aller drei Standorte (Forum, Bensberg,
  Paffrath) und einem Link zur Website der Stadt.
- Alle Bereiche außer der Übersicht sind eigene Karten zum Auf- und Zuklappen.
  Die App merkt sich, was zugeklappt ist.

### Geändert
- Neue Reihenfolge: Übersicht, Abholbereit, Ausgeliehen, Vorgemerkt,
  Merkliste, Gebühren, Öffnungszeiten, Ausweis.
- Die Übersichtskarte zeigt nächste Rückgabe, Anzahl der Ausleihen und offene
  Gebühren, dazu ab 60 Tagen vor Ablauf die Warnung zum Ausweis. Name und
  Ausweisnummer stehen jetzt in der Karte „Ausweis“, zusammen mit „gültig bis …“
  bzw. der Ablauf-Warnung.
- Die Gebühren-Karte startet zugeklappt, solange nichts offen ist.

## [1.8.2] - 2026-10-04

### Geändert
- Übersichtskarte: „Nächste Rückgabe“ steht jetzt links vor „Ausgeliehen“.
- Link im Über-Dialog zeigt auf die neue Adresse des Repositorys.

## [1.8.1] - 2026-10-04

### Geändert
- Warnung zum Ausweisablauf nur noch 30, 14 und 7 Tage vorher sowie am
  Ablauftag, statt wöchentlich ab 30 Tagen. Nach dem Ablauf kommt keine
  Meldung mehr.
- Übersichtskarte: Die nächste Rückgabe steht jetzt groß oben, farbig nach
  Dringlichkeit; die offenen Gebühren rücken klein darunter.

### Behoben
- Benachrichtigungen kommen frühestens um 9 Uhr und nie mehr nachts. Bisher
  konnte sich der tägliche Check verschieben oder ohne Netz nachts nachgeholt
  werden.

## [1.8] - 2026-09-26

### Neu
- Titel lassen sich von der Merkliste entfernen (Lesezeichen-Symbol).
- Die Merkliste zeigt bis zu 20 Einträge, bei mehr einen Hinweis mit Link zur
  Website.

## [1.7] - 2026-09-26

### Geändert
- „Konto hinzufügen“ steht nur noch im Drei-Punkte-Menü, nicht mehr doppelt im
  Konto-Umschalter.
- Warnung zum Ausweisablauf höchstens einmal pro Woche statt täglich.
- Lizenz: PolyForm Noncommercial 1.0.0.

## [1.6] - 2026-09-24

### Neu
- Ausleihen zeigen die Medienart (Buch, Bilderbuch, Tonie, Spiel …) mit Symbol.
- Menü „Über die App“ mit Version, GitHub-Link und Kontakt.

### Geändert
- App heißt jetzt Stadtbücherei-GL-App. Updates von 1.5 laufen weiter.

## [1.5] - 2026-09-13

### Behoben
- Die App meldet wieder die richtige Versionsnummer (1.4 zeigte intern noch 1.3).

## [1.4] - 2026-09-13

Gleicher Stand wie 1.3, versehentlich mit Versionsnummer 1.3 gebaut.

## [1.3] - 2026-09-13

Erste veröffentlichte Version.

### Neu
- Ausgeliehene Medien mit Countdown bis zur Rückgabe, Verlängern einzeln oder
  alle auf einmal.
- Gebühren, Vormerkungen, Merkliste.
- Mehrere Ausweise mit Konto-Umschalter.
- Erinnerungen vor Fristende und Warnung vor Ausweisablauf.

[Unreleased]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.11.2...HEAD
[1.11.2]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.11.1...v1.11.2
[1.11.1]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.5...v1.11.0
[1.10.5]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.4...v1.10.5
[1.10.4]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.9.1...v1.10.0
[1.9.1]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.8.2...v1.9.0
[1.8.2]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.8...v1.8.1
[1.8]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.7...v1.8
[1.7]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.6...v1.7
[1.6]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.5...v1.6
[1.5]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.4...v1.5
[1.4]: https://github.com/klggr81/Stadtbuecherei-GL-App/compare/v1.3...v1.4
[1.3]: https://github.com/klggr81/Stadtbuecherei-GL-App/releases/tag/v1.3
