# Wärmepumpe – Ventil-Synchronisation (Sammeln & Freigeben)

**Version 1.4.0** · Home Assistant Blueprint (Automation)

Eine Wärmepumpe ohne Leistungsmodulation, die in der Übergangszeit mit kleinem Puffer und kleiner Heizlast betrieben wird, taktet: Der Puffer ist in Minuten voll, der Verdichter schaltet ab. Dieser Blueprint nutzt den Estrich als zusätzlichen Puffer. Er sammelt den Wärmebedarf der Räume und öffnet die Ventile aller Räume mit Bedarf **gemeinsam**, solange die Wärmepumpe läuft. Die Last steigt, die Läufe werden länger, und die Pausen dazwischen auch.

## Wie es funktioniert

1. Jeder Raumregler (z. B. Generic Thermostat) schaltet nicht mehr das echte Ventil, sondern einen virtuellen Schalter. Dessen Zustand ist der **Bedarf** des Raums. Da der Generic Thermostat als Heizer nur `switch`-Entitäten zulässt, ist das ein Template-Schalter als Adapter vor einem `input_boolean`.
2. Der Blueprint erkennt anhand einer Leistungsmessung, ob die Wärmepumpe läuft.
3. **Freigabe:** Wenn mindestens *N* Räume Bedarf haben (oder der älteste Bedarf die *Höchstwartezeit* erreicht) und seit dem Ende der letzten Freigabe bzw. des letzten Laufs (je nachdem, was später war) die *Mindestpause* vergangen ist, werden die Ventile aller Räume mit Bedarf geöffnet. Der Puffer entleert sich, die Wärmepumpe startet.
4. Läuft die Wärmepumpe, bleiben alle Ventile mit Bedarf offen. Dazu öffnen die **Bypass-Ventile** (z. B. das Bad) für den Mindestdurchfluss. **Dauerhaft offene Ventile** (z. B. ein Handtuchheizkörper ohne eigenen Regler) bleiben offen, solange "Sync aktiv" an ist. Ist es aus, ist der Bypass inaktiv: Bypass-Ventile sind geschlossen, außer sie gehören zu einem Raum mit Bedarf (dann folgen sie wie jedes Raumventil dem Bedarf). Dauerhaft offene Ventile fasst der Blueprint bei "Sync aktiv" = aus nicht an, sie können manuell bedient werden.
5. Mit dem Laufende endet die Freigabe, die Ventile schließen. Der Bedarf bleibt in den virtuellen Schaltern erhalten, bis der Raumregler ihn selbst beendet.

Die Ventile werden bei jeder Änderung eines Bedarfsschalters, bei Laufstart und Laufende sowie im einstellbaren Sicherheitstakt (Standard 5 Minuten) abgeglichen. Nur Ventile, deren Istzustand vom Sollzustand abweicht, werden geschaltet, mit einer kleinen Pause dazwischen.

## Voraussetzungen

- Home Assistant 2024.10 oder neuer.
- Pro Regler (Heizer) ein `input_boolean` als Bedarf und ein Template-Schalter als Adapter. Der Adapter wird als Heizer des Reglers eingetragen, der `input_boolean` in der Zuordnung des Blueprints.
- Echte Ventile als `switch` (`an` = offen, sonst "Ventile invertiert" aktivieren).
- Drei Helfer (`input_boolean`): *Lauf aktiv*, *Freigabe aktiv*, *Sync aktiv*. Eine fertige Vorlage liegt in [`heat_pump_valve_sync_helpers.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_helpers.yaml).
- Eine Leistungsmessung der Wärmepumpe in Watt.

## Einrichtung

1. **Helfer anlegen:** Inhalt von [`heat_pump_valve_sync_helpers.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_helpers.yaml) als Package einbinden und für jeden Regler einen Bedarfsschalter plus Adapter-Schalter ergänzen.
2. **Raumregler umstellen:** Bei jedem Generic Thermostat den Heizer vom echten Ventil auf den eigenen Adapter-Schalter (`switch.<regler>_heater_adapter`) ändern. In die Zuordnung des Blueprints kommt dagegen der `input_boolean` (`demand`).
3. **Blueprint importieren** und eine Automatisierung daraus erstellen.
4. **Zuordnung eintragen** (siehe unten), dieselben Bedarfsschalter noch einmal in der Liste "Bedarfsschalter (für die Auslösung)" auswählen, Leistungsmessung und die drei Helfer auswählen.
5. **Zuerst mit "Sync aktiv" = aus starten.** Die Ventile folgen dann direkt dem Bedarf. Prüfe, ob alle Ventile wie erwartet schalten, erst dann "Sync aktiv" einschalten.

### Beispiel für die Zuordnung

```yaml
- demand: input_boolean.egwz_fenster_heat_demand
  valves: switch.egwz_heizventil_fenster
- demand: input_boolean.egwz_tuer_heat_demand
  valves: switch.egwz_heizventil_tuer
- demand: input_boolean.egkueche_heat_demand
  valves: switch.egkueche_heizventil
```

`demand` und `valves` dürfen je ein einzelner Eintrag oder eine Liste sein. Ein Ventil darf in mehreren Einträgen vorkommen. Es öffnet, sobald irgendein zugehöriger Bedarf besteht.

## Parameter

| Parameter | Standard | Bedeutung |
|---|---|---|
| Schwelle "Wärmepumpe läuft" | 500 W | Leistung, ab der ein Lauf erkannt wird |
| Einschaltverzögerung | 60 s | So lange muss die Leistung darüber liegen |
| Ausschaltverzögerung | 120 s | So lange muss sie darunter liegen |
| Mindestanzahl Räume | 2 | Freigabe ab so vielen Räumen mit Bedarf |
| Mindestpause zwischen Freigaben | 45 min | Hauptstellschraube für die Zahl der Starts |
| Höchstwartezeit | 60 min | Freigabe auch bei weniger Räumen nach dieser Zeit |
| Höchstdauer einer Freigabe | 180 min | Schutz, falls kein Lauf folgt |
| Höchstdauer "Lauf aktiv" | 4 h | Schutz vor hängendem Helfer |
| Sicherheitstakt | 5 min | Zeitgesteuerter Abgleich für Pausen-Ablauf und verpasste Ereignisse |
| Ventile regelmäßig neu setzen (Keep-alive) | aus | Sendet allen Ventilen im eingestellten Abstand ihren Sollzustand, auch ohne Änderung. Für Ventile, die ihre Einstellung verlieren oder in HA nur einen angenommenen Zustand haben (optimistic mode) |
| Abstand Keep-alive | 30 min | 10, 15, 20 oder 30 Minuten |
| Pause zwischen Schaltvorgängen | 100 ms | Abstand beim Schalten mehrerer Ventile |

**Tuning:** Zu viele Starts: *Mindestpause* erhöhen. Räume bleiben zu kalt: *Mindestpause* und *Höchstwartezeit* verkleinern. Beobachte Starts pro Tag, Laufzeit pro Start und die Raumtemperaturen, jeweils bei vergleichbarem Wetter.

## Grenzen und Sicherheit

- **Notfall-Rückbau:** Wird die Automatisierung deaktiviert oder gelöscht, bleiben die Ventile im letzten Zustand stehen, und die Räume bekommen keine Wärme mehr, weil der Bedarf nur noch in den virtuellen Schaltern liegt. Dann bei den Raumreglern den Heizer wieder auf das echte Ventil umstellen.
- **Ein Adapter, ein Regler:** Ein Adapter darf immer nur von **einem** Regler geschaltet werden. Zwei Regler auf demselben Adapter überschreiben sich gegenseitig, z. B. bei Neustart oder `keep_alive`: Der Regler ohne Bedarf setzt den Bedarf des anderen wieder zurück. Räume mit mehreren Reglern bekommen deshalb pro Regler einen eigenen Bedarfsschalter und Adapter. Die Zuordnung darf mehrere `demand`-Einträge für dasselbe Ventil enthalten (ODER-Verknüpfung).
- **Mindestdurchfluss:** Mindestens ein Bypass-Ventil oder dauerhaft offenes Ventil sollte eingetragen sein, sonst fehlt der Wärmepumpe bei geschlossenen Ventilen der Durchfluss. Ventile öffnen thermisch mit Verzögerung (ca. 3 Minuten). Der Bypass öffnet deshalb schon bei der Freigabe.
- **Anlaufstrom:** Durch das gemeinsame Öffnen schalten regelmäßig viele thermische Antriebe gleichzeitig. Prüfe Absicherung, Netzteil bzw. Trafo und Relaismodule auf den Anlaufstrom aller Antriebe.
- **Auflösung:** Bedarfsänderungen lösen sofort aus, sofern der Schalter in der Liste "Bedarfsschalter (für die Auslösung)" steht. Der Ablauf von Mindestpause und Höchstwartezeit wird im Sicherheitstakt erkannt, also bis zu so viele Minuten später, wie dort eingestellt sind.
- **Traces:** Der Blueprint speichert 50 Traces statt der Standardwerte. Dank der Auslösung per Ereignis füllen sie sich nicht mehr im Minutentakt.
- **Fehlerhafte Schaltbefehle:** Schlägt das Schalten eines Ventils fehl, werden die übrigen Ventile trotzdem geschaltet. Das Ventil wird beim nächsten Abgleich erneut versucht.
- **Neustart und Neuladen:** "Lauf aktiv" wird beim Start von Home Assistant und beim Neuladen der Automatisierungen anhand der Leistungsmessung neu bestimmt. Wartezeiten zählen ab den gespeicherten Zeitstempeln der Helfer weiter.
- **Warmwasser:** Heiz- und Warmwasserläufe werden nicht unterschieden. Bei einem reinen Warmwasserlauf öffnen die Ventile ohne Wirkung. Die Mindestpause zählt auch nach einem solchen Lauf ohne Freigabe ab dessen Ende.
- Der Blueprint ersetzt keine Schutzfunktionen der Wärmepumpe.

## Fehlersuche

- **Ventile schalten nicht:** *Sync aktiv* prüfen und in den Automatisierungs-Traces nachsehen, ob die Zuordnung (YAML) korrekt gelesen wird. Ventile mit Zustand `unavailable` werden übersprungen.
- **Ventile öffnen/schließen invertiert:** "Ventile invertiert" umschalten.
- **Neuer Bedarf wird erst spät erkannt:** Prüfen, ob der Bedarfsschalter in der Liste "Bedarfsschalter (für die Auslösung)" steht.
- **Freigabe kommt nie:** Mindestpause und Höchstwartezeit prüfen, ebenso, ob die Bedarfsschalter tatsächlich vom Raumregler geschaltet werden.
- **Lauf wird nicht erkannt:** Schwelle und Leistungsmessung prüfen. Der Helfer *Lauf aktiv* sollte beim Verdichterlauf nach der Einschaltverzögerung auf `an` gehen.

## Monitoring (optional)

Zwei zusätzliche Dateien zeigen den Zustand des Systems übersichtlich an. Sie ändern am Blueprint nichts. Sie liegen im Ordner [`extras/heat_pump_valve_sync/`](../../extras/heat_pump_valve_sync/) und nicht neben dem Blueprint, damit Home Assistant sie nicht als Blueprints einzulesen versucht.

<img width="1023" height="843" alt="monitoring1" src="https://github.com/user-attachments/assets/f99e5009-b28b-4c96-ac32-78b6fcf6e1c2" />

**Einstellungen kommen aus der Automatisierung.** Der Blueprint sendet beim Start, beim Neuladen, beim Umschalten von "Sync aktiv" und im Sicherheitstakt das Ereignis `heat_pump_valve_sync_config` mit Zuordnung, Bypass- und dauerhaft offenen Ventilen, Helfern, Leistungsmessung, Schwelle, Verzögerungen, Mindestpause und Wartezeiten. Am Ende jedes Laufs sendet er `heat_pump_valve_sync_run_end` mit der Laufdauer in Minuten, bereinigt um Ein- und Ausschaltverzögerung. Das Monitoring liest nur diese Ereignisse, Einstellungen werden nicht doppelt gepflegt.

- [`heat_pump_valve_sync_monitor.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_monitor.yaml) (Package):
  - `sensor.heat_pump_valve_sync_config`: speichert die Einstellungen als Attribute. Nach dem Einbinden sind sie spätestens nach einem Sicherheitstakt da, sofort mit "Automatisierungen neu laden".
  - Status-Text, Regler mit Bedarf, ältester Bedarf, Restzeit der Mindestpause. Sie lesen Helfer, Zuordnung und Mindestpause aus der Konfiguration.
  - `sensor.heat_pump_valve_sync_run_today`: Durchschnitt der Lauf-Dauer heute, Attribute `day`, `count`, `min`, `max`, `last_run`, `total`. Um Mitternacht gehen die Tageswerte in `sensor.heat_pump_valve_sync_run_yesterday` (Durchschnitt als Zustand, Attribute `day`, `count`, `min`, `max`, `total`). Für Diagramme gibt es Min, Max und Anzahl des Vortags zusätzlich als eigene Entitäten (`sensor.heat_pump_valve_sync_run_yesterday_min`, `_max`, `_count`, mit Langzeitstatistik).
  - **Neustartfest:** Die Tageswerte stehen in zwei Eingabetext-Helfern (`input_text.heat_pump_valve_sync_stat_today` und `_yesterday`, JSON, nicht von Hand ändern). Die Automatisierung "WP Ventil-Sync Statistik" aus demselben Package schreibt sie bei jedem Lauf-Ende und verschiebt um Mitternacht, beim Start von Home Assistant und beim Neuladen der Automatisierungen den alten Tag nach "Vortag". Neustarts und Neuladen der Templates verlieren daher keine Werte. Nach dem ersten Einbinden zuerst `input_text`, dann Automatisierungen und Templates neu laden (oder Home Assistant neu starten).
  - Starts und Laufzeit seit Mitternacht (`history_stats`). **Einstellen:** Dort steht als einzige feste Angabe die Entity-ID des Helfers "Lauf aktiv", weil `history_stats` keine Templates erlaubt.
- [`heat_pump_valve_sync_dashboard.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard.yaml) (Dashboard): Statuskopf, Chips (Sync, Lauf, Freigabe, Bedarf, Pause, Starts, Laufzeit, Lauf-Dauer Ø/Min/Max, Vortag), Ventilübersicht "Ventile real", je Etage ein Raster mit einer Kachel pro Regler und die Mindestdurchfluss-Ventile. Die View besteht aus Abschnitten (`type: sections`). Benötigt die HACS-Erweiterungen `mushroom`, `button-card` und `card-mod`. Zwei Wege: Die Datei `heat_pump_valve_sync_dashboard.yaml` komplett im Raw-Konfigurationseditor eines neuen Dashboards einfügen, oder in ein bestehendes Dashboard einbauen: Teil 1 (die Vorlage `vsync_tile` unter `button_card_templates:` auf oberster Ebene, weil Vorlagen für das ganze Dashboard gelten; zu kopieren aus `heat_pump_valve_sync_dashboard.yaml`) und Teil 2 (eine der View-Fassungen, siehe [Dateien](#dateien)) als weiteren Eintrag unter `views:`.
  - Aus der Konfiguration gelesen: Leistungsmessung, Helfer "Lauf aktiv" und "Freigabe aktiv", Bypass- und dauerhaft offene Ventile (Namen aus dem Anzeigenamen der Entität).
  - Bei "Sync aktiv" = aus blendet das Dashboard die Chips Freigabe, Bedarf und Pause sowie den Legendeneintrag "wartet auf Freigabe" aus. Bypass-Ventile erscheinen unter Mindestdurchfluss ausgegraut als "inaktiv", ihr Schaltzustand bleibt sichtbar. Lauf, Starts, Laufzeit und Lauf-Dauer bleiben, damit sich Zeiten mit und ohne Sync vergleichen lassen.
  - Fest eingetragen: die Raumkacheln (Climate, Bedarfsschalter, Ventil), die Kurznamen in "Ventile real" und der Helfer "Sync aktiv" im Sync-Chip, weil das Umschalten eine feste Entität braucht.
  - Die Etagenzähler erkennen die Etage am Namensschema der Bedarfsschalter (`ug…`/`kino…`, `eg…`, `og…`).

## Erfahrungen
Eine einfache Statistikanzeige zeigt, dass nach dem testweisen Abschalten der Sammelfunktion am 1. Dez einen Abfall der max, min und mittleren Laufzeiten der WP bei ähnlichen Außentemperaturen auftritt. Der Test wird in der Folgewoche mit Sync=an (Automation aktiv) weitergeführt.

<img width="481" height="310" alt="monitoring2" src="https://github.com/user-attachments/assets/ec2be8db-9d4d-438c-96cc-64c5f11b9917" />


## Dateien

Blueprint (`automation/heat_pump_valve_sync/`):

- `heat_pump_valve_sync.yaml`: der Blueprint
- `CHANGELOG.md`: Änderungshistorie

Ergänzungen ([`extras/heat_pump_valve_sync/`](../../extras/heat_pump_valve_sync/)). Über den Link "roh" lässt sich der Inhalt direkt kopieren oder herunterladen:

- [`heat_pump_valve_sync_helpers.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_helpers.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_helpers.yaml)): Vorlage für die Helfer (Bedarfsschalter und Adapter), als Package einbinden
- [`heat_pump_valve_sync_monitor.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_monitor.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_monitor.yaml)): Monitoring-Package (optional)
- [`heat_pump_valve_sync_dashboard.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard.yaml)): komplettes Dashboard für den Raw-Konfigurationseditor eines neuen Dashboards (optional)
- [`heat_pump_valve_sync_dashboard_view.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view.yaml)): nur die View (`max_columns: 4`), beginnt bei Spalte 0, zum Einbau unter `views:` eines bestehenden Dashboards (um 2 Spalten einrücken)
- [`heat_pump_valve_sync_dashboard_view_eingerueckt.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view_eingerueckt.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view_eingerueckt.yaml)): dieselbe View, bereits eingerückt (`max_columns: 2`, `dense_section_placement: true`)
- [`heat_pump_valve_sync_dashboard_view_editor.yaml`](../../extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view_editor.yaml) ([roh](https://raw.githubusercontent.com/jubie25/blueprints/main/extras/heat_pump_valve_sync/heat_pump_valve_sync_dashboard_view_editor.yaml)): die View für den YAML-Editor einer einzelnen View ("View bearbeiten" → "YAML"), ohne führendes "- "

Die View-Fassungen brauchen die Vorlage `vsync_tile` unter `button_card_templates:` auf oberster Ebene des Dashboards. Sie steht in `heat_pump_valve_sync_dashboard.yaml` (Abschnitt `button_card_templates:` bis vor `views:`).
