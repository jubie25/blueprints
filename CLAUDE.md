# Arbeitsanweisung für Claude

Dieses Repository enthält Home-Assistant-Blueprints von jubie25. Diese Datei ist das gemeinsame Gedächtnis für alle Arbeitsplätze: Claude Code liest sie in jeder Sitzung automatisch. Neue Erkenntnisse, Entscheidungen und offene Aufgaben hier eintragen und mit committen, nicht nur im Chat festhalten.

## Privates Gedächtnis

Dieses Repository ist öffentlich. Alles, was nicht öffentlich werden soll (Angaben zur eigenen Installation, persönliche Vorlieben, Arbeitsstand), steht im privaten Repository `jubie25/claude-notes` in dessen `CLAUDE.md`. Zu Beginn einer Sitzung prüfen, ob es verfügbar ist (Cloud: als zweites Repo ausgewählt, lokal: `../claude-notes`), und es lesen. Hier im öffentlichen Repo niemals Zugangsdaten, IP-Adressen, Adressen oder Personenbezogenes eintragen.

## Sprache und Stil

- Mit dem Nutzer Deutsch sprechen. README, CHANGELOG und Kommentare in den Blueprints auf Deutsch.
- Ordner- und Dateinamen, Entity-IDs und `unique_id`s englisch in `snake_case`. Friendly Names deutsch.

## Aufbau

- `automation/<name>/`: nur der Blueprint `<name>.yaml` plus `README.md` und `CHANGELOG.md`. Keine weiteren YAML-Dateien, denn Home Assistant liest den Ordner rekursiv und meldet jede andere YAML als fehlerhaften Blueprint.
- `extras/<name>/`: Ergänzungen, die keine Blueprints sind (Helfer- und Monitoring-Packages, Dashboards). Die README des Blueprints verlinkt sie (relativer Link plus Link zur Rohdatei).
- `tests/<name>/`: Tests. Derzeit nur `legionella_heater_control` (pytest mit echter HA-Engine, Python 3.14):
  `pytest tests/legionella_heater_control -m "not slow"` (schnell), ohne `-m` alle.
- Ordnername = Dateiname des Blueprints. Dateinamen nicht umbenennen: HA speichert importierte Blueprints unter `blueprints/automation/jubie25/<dateiname>.yaml`, und Automationen verweisen darauf.

## Konventionen für Blueprints

- `source_url` zeigt auf `https://github.com/jubie25/blueprints/blob/main/automation/<name>/<name>.yaml`. Bei Pfadänderungen anpassen, ebenso den Import-Button in der README.
- Version nach SemVer. Sie steht in Kopfkommentar, Beschreibung (`**Version x.y.z**`), README und CHANGELOG und muss überall gleich sein. Keine Versionsnummer im Blueprint-Namen, Dateinamen oder in Entity-IDs.
- CHANGELOG nach Keep a Changelog (deutsch: Hinzugefügt, Geändert, Behoben, Entfernt). Änderungen, die nur Doku oder Ablage betreffen, ohne Versionssprung unter einer eigenen Überschrift mit Datum eintragen.
- Bei jeder Änderung am Blueprint: Version erhöhen, CHANGELOG und README nachziehen, `min_version` prüfen.
- Ergänzungen in `extras/` haben eigene Versionen (z. B. "Monitoring 1.10.0"), die im CHANGELOG des Blueprints mitgeführt werden.

## Git

- Nicht direkt auf `main` arbeiten. Auf einem eigenen Branch committen, pushen und einen Pull Request öffnen, wenn der Nutzer das möchte. Gemergt wird vom Nutzer.
- Vor der Arbeit `main` holen, denn der Nutzer arbeitet von mehreren Rechnern aus.

## Hinweise zur Umgebung des Nutzers

- Helfer des Ventil-Sync heißen in der Praxis `input_boolean.bphelper_ventilsync_lauf_aktiv`, `..._freigabe_aktiv`, `..._sync_aktiv` (nicht die Beispielnamen aus `extras/heat_pump_valve_sync/heat_pump_valve_sync_helpers.yaml`).
- Nach dem Umbau der Ordnerstruktur (PR #1, 2026-12-05) muss in den lokalen HA-Kopien von Heizzyklenzähler, Legionellenschaltung und Ventil-Sync die `source_url` auf den neuen Pfad gesetzt werden, damit "Blueprint erneut importieren" funktioniert. Stand: noch offen, der Nutzer erledigt das selbst.

## Offene Aufgaben

1. **Ventil-Sync: editierbarer Starts-Zähler.** `sensor.wp_ventil_sync_starts_heute` und `..._laufzeit_heute` sind `history_stats`-Sensoren in `extras/heat_pump_valve_sync/heat_pump_valve_sync_monitor.yaml`. Sie zählen aus der Recorder-Historie neu und lassen sich nicht von Hand korrigieren. Fällt die Leistungsmessung aus, fehlen Läufe dauerhaft. Ziel: robuste, korrigierbare Lösung, z. B. ein `counter` (per `counter.set_value` setzbar, neustartfest), der bei `heat_pump_valve_sync_run_end` oder beim Einschalten von "Lauf aktiv" hochzählt und um Mitternacht zurückgesetzt wird. Alternativ ein Korrektur-`input_number`, der zum `history_stats`-Wert addiert wird. Dashboard-Fassungen in `extras/heat_pump_valve_sync/` mit anpassen, Monitoring-Version und CHANGELOG nachziehen.
2. **switch_off_device_when_idle:** Beim Start von HA startet der Timer, ohne die Leistung zu prüfen (siehe README, "Grenzen"). Möglicher Fix: im Zweig `ha_start` nur starten, wenn die Leistung unter der Schwelle liegt. Außerdem steht die Version noch im Blueprint-Namen (`v1.1.0`), entgegen der Konvention. Nur nach Rücksprache ändern.
3. **Ventil-Sync, Dashboard-Dateien:** Die Kommentare in den View-Fassungen verweisen auf `heat_pump_valve_sync_dashboard_head.yaml`, die es nicht gibt. Die Vorlage `vsync_tile` steht in `heat_pump_valve_sync_dashboard.yaml`. Entweder die Kopfdatei anlegen oder die Kommentare korrigieren.
