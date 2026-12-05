# Gerät nach Inaktivität ausschalten (leistungsbasiert)

**Version 1.1.0** · Home Assistant Blueprint (Automation) · Änderungen: [CHANGELOG.md](CHANGELOG.md)

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fjubie25%2Fblueprints%2Fblob%2Fmain%2Fautomation%2Fswitch_off_device_when_idle%2Fswitch_off_device_when_idle.yaml)

Schaltet ein Gerät über seinen Schalter (z. B. einen Shelly) aus, wenn die gemessene Leistung eine festgelegte Zeit lang unter einer Schwelle liegt. Das gilt sowohl, wenn das Gerät nach dem Einschalten nie aktiv wurde, als auch, wenn ein Vorgang (z. B. ein Waschgang) beendet ist. Die Wartezeit läuft in einem Timer-Helfer und übersteht damit Neustarts. Bei Kommunikationsfehlern zum Schalter (z. B. WLAN-Aussetzern) versucht der Blueprint das Ausschalten mehrfach und holt es nach, sobald der Schalter wieder erreichbar ist.

## Wie es funktioniert

| Ereignis | Reaktion |
|---|---|
| Schalter geht auf `an` | Timer startet mit der *Inaktivitäts-Dauer* |
| Leistung steigt über die Schwelle | Timer wird abgebrochen (Gerät arbeitet) |
| Leistung fällt unter die Schwelle, Schalter ist `an` | Timer startet neu |
| Schalter geht auf `aus` | Timer wird abgebrochen |
| Timer abgelaufen, Schalter ist `an` | Ausschalten, bei Fehlern bis zu 5 Versuche im Abstand von 15 s, bis der Schalter `aus` meldet |
| Home Assistant startet, Schalter ist `an`, Timer läuft nicht | Timer startet (Nachholen nach Neustart) |
| Schalter war `unavailable` und ist wieder da, ist `an`, Leistung unter der Schwelle, Timer `idle` | Sofort ausschalten (der Timer ist während des Ausfalls abgelaufen) |

Die Dauer, die im Timer-Helfer selbst eingetragen ist, spielt keine Rolle. Der Blueprint startet den Timer immer mit der *Inaktivitäts-Dauer* aus der Automation.

## Voraussetzungen

- Ein `switch`, der das Gerät schaltet.
- Ein Leistungssensor (`sensor`, Geräteklasse `power`) für das Gerät.
- Ein **eigener** Timer-Helfer pro Automation (*Einstellungen → Geräte & Dienste → Helfer → Timer*). Empfohlen: im Helfer "Zustand beim Start von Home Assistant wiederherstellen" einschalten, damit ein laufender Timer einen Neustart übersteht.

## Eingaben

| Eingabe | Beschreibung | Standard |
|---|---|---|
| Schalter | Schalter, der das Gerät steuert | – |
| Leistungssensor | Misst die aktuelle Leistungsaufnahme | – |
| Schwellwert (W) | Leistung unterhalb dieses Werts gilt als inaktiv (0 bis 1000 W) | 3 W |
| Inaktivitäts-Dauer | Zeit ohne Aktivität bis zum Ausschalten | 15 min |
| Timer-Helfer | Vorab angelegter Timer, nur für diese Automation | – |

## Einrichtung

1. Timer-Helfer anlegen (siehe Voraussetzungen).
2. Blueprint importieren: Button oben oder *Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren* mit der URL
   `https://github.com/jubie25/blueprints/blob/main/automation/switch_off_device_when_idle/switch_off_device_when_idle.yaml`
3. Automation aus dem Blueprint erstellen und die Eingaben setzen. Pro Gerät eine eigene Automation mit eigenem Timer.

## Grenzen

- Die Automation läuft im Modus `queued`. Während der Ausschalt-Versuche (bis etwa 75 s) werden weitere Ereignisse zurückgestellt und danach abgearbeitet.
- Beim Start von Home Assistant startet der Timer, ohne die Leistung zu prüfen. Arbeitet das Gerät in diesem Moment bereits über der Schwelle, bricht der Timer erst ab, wenn die Leistung erneut über die Schwelle steigt. Bleibt sie die ganze Zeit darüber, schaltet der Blueprint nach Ablauf ab, obwohl das Gerät noch arbeitet.
- Das Nachholen nach einem Ausfall setzt voraus, dass der Leistungssensor dann wieder einen Wert liefert. Ist er weiter `unavailable`, wird nicht ausgeschaltet.
- Der Schwellwert sollte über dem Standby-Verbrauch des Geräts und unter der Leistung im Betrieb liegen. Bei Geräten mit Pausen ohne Verbrauch (z. B. Einweichphasen) die *Inaktivitäts-Dauer* länger als die längste Pause wählen.

## Dateien

- `switch_off_device_when_idle.yaml`: der Blueprint
- `CHANGELOG.md`: Änderungshistorie
