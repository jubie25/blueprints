# Changelog

Alle wesentlichen Änderungen an diesem Blueprint. Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionierung nach [SemVer](https://semver.org/lang/de/).

## Ablage - 2026-12-05

### Geändert
- Helfer-, Monitoring- und Dashboard-Dateien liegen jetzt unter `extras/heat_pump_valve_sync/` statt neben dem Blueprint. Home Assistant liest den Blueprint-Ordner rekursiv ein und hätte sie sonst als fehlerhafte Blueprints gemeldet. Inhalt und Versionen der Dateien sind unverändert, die README verlinkt sie.
- `source_url` zeigt auf den korrekten Pfad (`automation/heat_pump_valve_sync/…`, vorher mit Großbuchstaben und damit nicht auffindbar). Die Blueprint-Version ändert sich dadurch nicht.

## Blueprint 1.4.0 - 2026-12-03

### Hinzugefügt
- Keep-alive: Auf Wunsch sendet die Automatisierung allen Ventilen im eingestellten Abstand (10 bis 30 Minuten) ihren Sollzustand, auch wenn sich nichts ändert. Für Ventile, die ihre Einstellung verlieren oder deren Zustand in HA nur angenommen ist (optimistic mode). Standard: aus. Nicht erreichbare Ventile werden übersprungen.

### Geändert
- Bei "Sync aktiv" = aus sind Bypass-Ventile geschlossen, außer sie gehören zu einem Raum mit Bedarf. Bisher blieben sie unberührt, ein beim Abschalten offenes Bypass-Ventil ohne Raumzuordnung blieb dadurch offen. Dauerhaft offene Ventile bleiben bei Sync aus weiterhin unberührt.

## Monitoring (optional) 1.10.0 (Dashboard) - 2026-12-03

### Geändert
- Bei "Sync aktiv" = aus blendet das Dashboard die Chips Freigabe, Bedarf und Pause sowie den Legendeneintrag "wartet auf Freigabe" aus. Unter Mindestdurchfluss erscheinen Bypass-Ventile ausgegraut mit "inaktiv (Sync aus)", ihr Schaltzustand bleibt sichtbar. In "Ventile real" sind dann nur noch die dauerhaft offenen Ventile unterstrichen.
- View-Editor-Fassung übernimmt die Anordnung der eigenen View (UG, OG, EG, Mindestdurchfluss mit Legende).

## Blueprint 1.3.0 - 2026-11-18

### Behoben
- Mindestpause und Höchstwartezeit zählen jetzt ab dem Ende der letzten Freigabe **oder** des letzten Laufs, je nachdem, was später war. Bisher zählte nur die Freigabe, nach einem Lauf ohne Freigabe (z. B. Warmwasser) konnte die nächste Freigabe sofort folgen.
- Der Sicherheitstakt korrigiert "Lauf aktiv" nicht mehr. Fiel ein Takt in die Ausschaltverzögerung, wurde der Lauf vorzeitig beendet (bei 5 min Takt und 60 s Verzögerung etwa jeder fünfte Lauf). Stattdessen wird "Lauf aktiv" beim Start von Home Assistant und beim Neuladen der Automatisierungen (`automation_reloaded`) aus der Leistungsmessung bestimmt.

### Hinzugefügt
- Ereignis `heat_pump_valve_sync_config` mit allen Einstellungen (beim Start, Neuladen, Umschalten von "Sync aktiv" und im Sicherheitstakt).
- Ereignis `heat_pump_valve_sync_run_end` mit `duration_min`, der Laufdauer bereinigt um Ein- und Ausschaltverzögerung.

## Monitoring (optional) 1.9.1 - 2026-11-20

### Behoben
- Die Tagesstatistik begann bei jedem Lauf, jedem Neustart und jedem Neuladen von vorn: Ø, Min und Max zeigten nur den letzten Lauf, nach einem Neustart blieben sie bis zum nächsten Lauf leer, und der Vortag wurde nie geschrieben. Ursache: Die Statistik-Automatisierung las den Helfer in eine eigene Variable. Home Assistant wandelt einen solchen Text selbst in ein Dict um, sobald er kein `null` mehr enthält (also ab dem ersten Lauf). `from_json` schlug danach fehl, und der gespeicherte Tag galt als leer. Jetzt wird der Helfer direkt im selben Template gelesen, der Vortag wird als JSON geschrieben.

## Monitoring (optional) 1.9.0 - 2026-11-19

### Hinzugefügt
- Eigene Entitäten für den Vortag, damit sie in Diagrammen und in der Langzeitstatistik erscheinen: `sensor.heat_pump_valve_sync_run_yesterday_min`, `_run_yesterday_max` (Minuten) und `_run_yesterday_count` (Anzahl Läufe). Alle mit `state_class: measurement`. Der Durchschnitt bleibt `sensor.heat_pump_valve_sync_run_yesterday`.

## Monitoring (optional) 1.8.1 - 2026-11-19

### Behoben
- Die Statistik-Automatisierung schrieb nie: Ein neuer Eingabetext-Helfer ohne Inhalt hat den Zustand `unknown`, und genau den hat die Schutzbedingung abgewiesen. Die Helfer blieben dadurch leer, "Lauf Heute" und "Lauf Vortag" ohne Werte. Jetzt bricht die Automatisierung nur noch bei `unavailable` ab.

## Monitoring (optional) 1.8.0 - 2026-11-18

### Geändert
- Die Statistik der Lauf-Dauer ist neustartfest. Bisher lagen Tageswerte und Vortag als Attribute eines Trigger-Sensors, die bei jedem Neustart und Neuladen der Templates verloren gingen (`yesterday_*` blieb dann `null`). Jetzt liegen sie in zwei Eingabetext-Helfern (`input_text.heat_pump_valve_sync_stat_today`, `_stat_yesterday`), die die neue Automatisierung "WP Ventil-Sync Statistik" schreibt. Die Sensoren `sensor.heat_pump_valve_sync_run_today` und `_run_yesterday` behalten ihre Entity-IDs und lesen nur noch daraus.
- Der Tageswechsel wird auch beim Start von Home Assistant und beim Neuladen der Automatisierungen erkannt, falls Mitternacht verpasst wurde.
- Pro Tag werden nur noch Anzahl, Summe, Min, Max und letzter Lauf gespeichert (kein Attribut `durations` mehr), damit die 255 Zeichen eines Eingabetexts immer reichen.

### Entfernt
- Attribute `yesterday_*` und `durations` von `sensor.heat_pump_valve_sync_run_today`. Das Dashboard nutzt sie nicht.

### Hinweis zum Umstieg
- Die bisher gezählten Läufe von heute gehen verloren, außer man übernimmt sie vorher (siehe Antwort im Chat).

## Monitoring (optional) 1.7.0 (Dashboard) - 2026-11-18

### Geändert
- Dashboard: Die View nutzt Abschnitte (`type: sections`, `max_columns: 4`) statt Masonry. Abschnitte: Status (Kopf, Chips, Ventile real, Legende), Untergeschoss, Erdgeschoss, Obergeschoss, Mindestdurchfluss.
- Dashboard: Zusätzlich in zwei Teilen (`heat_pump_valve_sync_dashboard_head.yaml` mit der Vorlage, `heat_pump_valve_sync_dashboard_view.yaml` mit der View) für den Einbau in ein bestehendes Dashboard. `button_card_templates` ist eine Einstellung des ganzen Dashboards und gehört deshalb in den Kopf, nicht in die View.
- Dashboard: Grün für "wartet auf Freigabe" ist `rgb(39,250,21)`.

## Monitoring (optional) 1.6.5 (Dashboard 1.6.3) - 2026-11-18

### Geändert
- Dashboard: Die Statusfarben der Kacheln und der Legende sind deckend (`color-mix` der Farbe mit dem Kartenhintergrund statt halbtransparentem `rgba`). Kachel und Legende zeigen dadurch dieselbe Farbe, unabhängig vom Etagenton dahinter und vom Theme.

## Monitoring (optional) 1.6.4 (Dashboard 1.6.2) - 2026-11-18

### Geändert
- Dashboard: Deutlichere Kachelfarben. heizt = klares Rot, wartet auf Freigabe = helles Grün, Ventil offen ohne Bedarf = Türkis, ruht = Kartenhintergrund wie bisher. Die Legende ist angepasst.

## Monitoring (optional) 1.6.3 (Dashboard) - 2026-11-18

### Geändert
- Dashboard 1.6.1: "wartet auf Freigabe" ist jetzt orange statt gelb. Damit sich "heizt" davon abhebt, ist es rot statt orange. Die Legende ist angepasst.

## Monitoring (optional) 1.6.2 - 2026-11-18

### Geändert
- "Lauf Heute" legt seine Attribute schon beim Start von Home Assistant und beim Neuladen der Templates an, nicht erst beim ersten Laufende. Vorhandene Tageswerte bleiben dabei erhalten. Damit verschwindet auch der Spook-Hinweis auf fehlende `yesterday_*`-Attribute.

## Monitoring (optional) 1.6.1 - 2026-11-18

### Behoben
- "Lauf Heute" las die bisherigen Tageswerte über `this`. In den Variablen eines Trigger-Blocks gibt es `this` aber nicht, die Liste begann deshalb bei jedem Lauf neu, und die Vortageswerte wurden nie übernommen. Der Sensor liest seine eigenen Attribute jetzt über die Entity-ID.

## Monitoring (optional) 1.6.0 - 2026-11-18

### Geändert
- Package: Neuer Sensor `sensor.heat_pump_valve_sync_config` speichert die Einstellungen der Automatisierung. Status, Regler mit Bedarf, ältester Bedarf und Pause Rest lesen Helfer, Zuordnung und Mindestpause daraus. Die festen Werte `min_pause`, `on_delay`, `off_delay` und die Helfernamen in den Templates entfallen. Pause Rest zählt wie der Blueprint ab Freigabe- oder Laufende.
- Package: "Lauf Heute" nimmt die Laufdauer aus dem Ereignis `heat_pump_valve_sync_run_end` statt sie selbst zu berechnen.
- Package: Fest bleibt nur der Helfer "Lauf aktiv" in den beiden `history_stats`-Sensoren.
- Dashboard: `vsync_special_cfg` entfällt. "Ventile real" und "Mindestdurchfluss" lesen Bypass- und dauerhaft offene Ventile aus der Konfiguration, die Namen kommen aus dem Anzeigenamen der Entität. Statuskopf (Leistung) und die Chips "Lauf" und "Freigabe" lesen ebenfalls daraus.

### Hinweise
- Voraussetzung ist Blueprint 1.3.0. Bis das erste Konfigurationsereignis eintrifft, zeigen Status und Mindestdurchfluss "Warte auf Einstellungen".

## Blueprint 1.2.0 - 2026-11-17

### Hinzugefügt
- Neues Feld "Bedarfsschalter (für die Auslösung)": Eine Änderung eines Bedarfsschalters löst die Automatisierung sofort aus. **Das Feld ist Pflicht; nach dem Update dort alle Bedarfsschalter aus der Zuordnung eintragen.**
- Neues Feld "Sicherheitstakt" (1, 2, 5, 10 oder 15 Minuten, Standard 5) statt des festen Minutentakts. Er erkennt das Ablaufen von Mindestpause und Höchstwartezeit.
- `stored_traces: 50`, damit die Traces nicht mehr nach wenigen Minuten überschrieben werden.
- Der Sicherheitstakt gleicht "Lauf aktiv" mit der Leistungsmessung ab und korrigiert so einen verpassten Schwellenübergang.

### Geändert
- `continue_on_error` beim Schalten der Ventile: Ein fehlgeschlagener Schaltbefehl bricht die Automatisierung nicht mehr ab, die übrigen Ventile werden trotzdem geschaltet.

## Monitoring (optional) 1.5.0 - 2026-11-17

### Hinzugefügt
- Package: Sensor `sensor.heat_pump_valve_sync_run_today` ("WP Ventil-Sync Lauf Heute"). Er berechnet beim Laufende die Dauer jedes Laufs aus dem Helfer "Lauf aktiv" und zieht den Versatz durch Ein- und Ausschaltverzögerung ab (`off_delay - on_delay`, Standard 50 s). Zustand ist der Tagesdurchschnitt in Minuten, Attribute: `count`, `min`, `max`, `last_run`, `total`, `durations`, `day`.
- Package: Um Mitternacht (oder beim ersten Lauf eines neuen Tages) werden die Tageswerte als `yesterday_*`-Attribute übernommen und der Sensor `sensor.heat_pump_valve_sync_run_yesterday` ("WP Ventil-Sync Lauf Vortag") liefert Durchschnitt, Min, Max, Anzahl und Summe des Vortags. Beide Sensoren haben `state_class: measurement` für Langzeitstatistiken.
- Dashboard: Chips für Durchschnitt, Min und Max der Lauf-Dauer heute sowie ein Chip "Vortag".

### Hinweise
- **Einstellen:** Im Package `on_delay` und `off_delay` auf die Werte der Automatisierung setzen (Einschalt- und Ausschaltverzögerung, Standard 10 s und 60 s).
- Die Auswertung beginnt mit dem ersten Laufende nach der Einbindung. Frühere Läufe fehlen.

## Monitoring (optional) 1.4.0 - 2026-11-17

### Geändert
- Dashboard: Jede Etage und "Mindestdurchfluss" liegt in einem Container (`vertical-stack`) mit einfarbigem, durchscheinendem Hintergrund (`card-mod`). Der Ton ist halbtransparent und passt sich damit dem Day- und dem Night-Theme an. Die Kacheln selbst tragen keinen Etagenton mehr, die Kopfzeilen sind schlicht.
- Dashboard: Benötigt zusätzlich die HACS-Karte `card-mod`.

## Monitoring (optional) 1.3.1 - 2026-11-17

### Geändert
- Dashboard: Statt des Farbstreifens am Rand tragen die Kacheln einer Etage im Ruhezustand einen dezenten, einfarbigen Hintergrund in der Etagenfarbe. Die Kopfzeile der Etage ist etwas kräftiger in derselben Farbe getönt. Die Statusfarben (heizt, wartet, offen) überlagern den Etagenton unverändert.

## Monitoring (optional) 1.3.0 - 2026-11-17

### Geändert
- Dashboard: Die Etagen sind dezent gruppiert. Jede Etage hat eine Kopfzeile mit farbigem Streifen und dem Zähler "x von n mit Bedarf". Die Kacheln der Etage tragen denselben Farbstreifen am linken Rand. Auch "Mindestdurchfluss" hat eine eigene Kopfzeile.

## Monitoring (optional) 1.2.1 - 2026-11-17

### Geändert
- Dashboard: Die Legende zeigt die Kachelfarben als Farbfelder mit Kurzbeschreibung statt als Fließtext.

## Monitoring (optional) 1.2.0 - 2026-11-17

### Geändert
- Dashboard: Bypass- und dauerhaft offene Ventile stehen nur noch in einer Liste (`vsync_special_cfg` am Dateianfang). Der Abschnitt "Mindestdurchfluss" ist eine dynamische Karte, die aus dieser Liste die Kacheln baut. "Ventile real" ergänzt Ventile, die keine Raumventile sind, automatisch in einer Zeile "+" und unterstreicht Bypass- und dauerhaft offene Ventile.
- Dashboard: Die Kacheln unter "Mindestdurchfluss" öffnen beim Tippen nicht mehr die Detailansicht.

## Monitoring (optional) 1.1.1 - 2026-11-17

### Behoben
- Package und Dashboard lasen die Helfer unter den Beispielnamen `heat_pump_valve_sync_running/_release/_enabled`. In der Praxis heißen sie `bphelper_ventilsync_lauf_aktiv/_freigabe_aktiv/_sync_aktiv`, deshalb blieben Lauf, Freigabe, Starts und Laufzeit auf 0, obwohl der Blueprint korrekt arbeitete. Die Namen sind angepasst. Wer andere Helfernamen nutzt, ersetzt sie in `heat_pump_valve_sync_monitor.yaml` und `heat_pump_valve_sync_dashboard.yaml`.
- Monitor: Mindestpause auf 30 min (Wert aus der Automatisierung).

## Monitoring (optional) 1.1.0 - 2026-11-16

### Hinzugefügt
- Dashboard: Kompakte Karte "Ventile real" mit dem tatsächlichen Zustand aller 25 Ventile (offen, zu, nicht erreichbar), gruppiert nach Etage, mit Zähler "x von 25 offen". Sie liest die Ventilschalter direkt und aktualisiert sich bei jeder Zustandsänderung.

## Monitoring (optional) 1.0.2 - 2026-11-16

### Behoben
- Dashboard: Das Feld für den Namen hieß `n`. YAML 1.1 liest das als `false`, der Raw-Editor schrieb daraus den Schlüssel `'false'`, und die Kachel zeigte den Namen nicht an. Das Feld heißt jetzt `lbl`.

### Geändert
- Dashboard: OGBad ist als dauerhaft offen beschriftet (Eintrag unter "Dauerhaft offene Ventile" im Blueprint), EGKüche bleibt Bypass.
- Dashboard: Entity-IDs auf den tatsächlichen Stand gebracht (`climate.egaz_thermostat_raum`, `climate.ogsz_thermostat_raum`, `switch.ogbad_handtuch_2`).
- Dashboard: Kachel-Text "Ventil offen ohne Bedarf" statt "(Lauf/Bypass)".

## Monitoring (optional) 1.0.1 - 2026-11-16

### Geändert
- Dashboard: Die Chips "Lauf" und "Freigabe" sind reine Statusanzeigen und lassen sich nicht mehr per Tipp umschalten. Die Chips mit Sensorwerten und die Mindestdurchfluss-Kacheln öffnen die Detailansicht statt zu schalten. Nur "Sync" schaltet weiterhin um.

## Monitoring (optional) 1.0.0 - 2026-11-16

### Hinzugefügt
- Package `heat_pump_valve_sync_monitor.yaml` mit Status-Text, Regler mit Bedarf, Alter des ältesten Bedarfs, Restzeit der Mindestpause sowie Starts und Laufzeit heute.
- Dashboard `heat_pump_valve_sync_dashboard.yaml` mit Statuskopf, Chips und einer Kachel pro Regler. Die Blueprint-Version ändert sich dadurch nicht.

## [1.1.1] - 2026-11-16

### Geändert
- Dokumentation: Pro Regler genau ein Bedarfsschalter und ein Adapter. Ein Adapter darf nie von zwei Reglern geschaltet werden (gegenseitiges Überschreiben bei Neustart oder `keep_alive`). Die Blueprint-Logik ist unverändert.

## [1.1.0] - 2026-11-16

### Hinzugefügt
- Eingabe "Dauerhaft offene Ventile": Diese Ventile bleiben offen, solange "Sync aktiv" an ist (z. B. ein Handtuchheizkörper ohne eigenen Regler als Mindestdurchfluss).

### Geändert
- Ist "Sync aktiv" aus, werden Bypass- und dauerhaft offene Ventile nicht mehr geschlossen, sondern nicht angefasst und können manuell bedient werden. Bisher wurden reine Bypass-Ventile im Rückfallmodus geschlossen.

## [1.0.0] - 2026-11-13

### Hinzugefügt
- Erste Version.
- Sammeln und Freigeben: Der Bedarf der Räume wird über virtuelle Schalter gesammelt und die Ventile werden gemeinsam geöffnet.
- Lauferkennung über eine Leistungsmessung mit Ein- und Ausschaltverzögerung (Helfer "Lauf aktiv").
- Freigabe nach Mindestanzahl Räume oder Höchstwartezeit, mit Mindestpause zwischen Freigaben.
- Bypass-Ventile für den Mindestdurchfluss.
- Zuordnung Bedarf → Ventile als YAML (ein Ventil darf mehreren Räumen zugeordnet sein).
- Rückfallmodus ("Sync aktiv" aus): Ventile folgen direkt dem Bedarf.
- Abgleich im Minutentakt, nur abweichende Ventile werden mit einstellbarer Pause geschaltet.
- Schutzfunktionen: Höchstdauer einer Freigabe, Höchstdauer "Lauf aktiv", Neubestimmung von "Lauf aktiv" beim Start von Home Assistant.
- Option "Ventile invertiert" für stromlos offene Ventile.
