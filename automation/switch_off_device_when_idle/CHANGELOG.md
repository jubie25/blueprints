# Changelog

Alle wesentlichen Änderungen am Blueprint „Gerät nach Inaktivität ausschalten (leistungsbasiert)“.
Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionierung nach [SemVer](https://semver.org/lang/de/).

## Dokumentation – 2026-12-05

### Hinzugefügt
- README und CHANGELOG. Die Versionsgeschichte stand bisher nur im Kopfkommentar des Blueprints. Der Blueprint selbst ist unverändert.

## [1.1.0] – 2026-10-02

Stand der ersten Ablage im Repository.

### Hinzugefügt
- Wiederholung beim Ausschalten: bis zu 5 Versuche im Abstand von 15 s, bis der Schalter `aus` meldet (Fehler werden abgefangen).
- Nachholen nach Verbindungsverlust: Kommt der Schalter aus `unavailable` zurück, ist `an`, die Leistung liegt unter der Schwelle und der Timer ist bereits abgelaufen, wird sofort ausgeschaltet.

## [1.0.0]

Erstveröffentlichung.

### Hinzugefügt
- Ausschalten nach einstellbarer Zeit unterhalb einer Leistungsschwelle, unabhängig davon, ob das Gerät nie aktiv war oder ein Vorgang beendet ist.
- Neustartfest über einen persistenten Timer-Helfer; beim Start von Home Assistant wird ein fehlender Timer nachgestartet.
