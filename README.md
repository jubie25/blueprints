# Home Assistant Blueprints

| Blueprint | Ordner |
|---|---|
| Wärmepumpe – Heizzyklenzähler (HT/NT, pro Tag) | [`automation/heat_cycle_counter`](automation/heat_cycle_counter) |
| Wärmepumpe – Ventil-Synchronisation (Sammeln & Freigeben) | [`automation/heat_pump_valve_sync`](automation/heat_pump_valve_sync) |
| Warmwasser Legionellenschaltung | [`automation/legionella_heater_control`](automation/legionella_heater_control) |
| Gerät nach Inaktivität ausschalten (leistungsbasiert) | [`automation/switch_off_device_when_idle`](automation/switch_off_device_when_idle) |
| Wandterminal – Display-Wakeup bei Präsenz | [`automation/wandterminal_display_wakeup`](automation/wandterminal_display_wakeup) |

Jeder Ordner enthält den Blueprint, eine README mit Einrichtung und Import-Hinweisen und ein CHANGELOG.

## Aufbau

- `automation/<name>/`: nur Blueprints (plus README und CHANGELOG). Dieser Ordner lässt sich unverändert nach `config/blueprints/automation/` synchronisieren; Home Assistant liest ihn rekursiv und würde jede andere YAML-Datei als fehlerhaften Blueprint melden.
- `extras/<name>/`: Ergänzungen zu einem Blueprint, die selbst keine Blueprints sind (Helfer-Packages, Monitoring, Dashboards). Die README des Blueprints verlinkt sie.
- `tests/<name>/`: automatisierte Tests zu einem Blueprint.
