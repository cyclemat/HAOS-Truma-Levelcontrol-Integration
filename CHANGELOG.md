# Changelog

## 2.0.2

### Behoben / Fixed
- HACS: Integration liegt jetzt unter `custom_components/truma_levelcontrol/`, `hacs.json` angelegt –
  das Repository lässt sich wieder als benutzerdefiniertes Repository hinzufügen (#1).
  HACS: integration moved to `custom_components/truma_levelcontrol/`, `hacs.json` added – the repository can be
  added as a custom repository again (#1).
- Übersetzungen liegen im Ordner `translations/`, `manifest.json` mit Dokumentations-Link, Issue-Tracker und
  Codeowner. / Translations moved to `translations/`; `manifest.json` now has documentation link, issue tracker and
  codeowner.

### Neu / New
- Eigenes Symbol und Logo im Ordner `brand/` (wird ab Home Assistant 2026.3 angezeigt).
  Own icon and logo in `brand/` (shown from Home Assistant 2026.3).
- Prüf-Workflow (HACS + Hassfest), nur manuell startbar. / Validation workflow (HACS + hassfest), manual start only.

## 2.0.1

### Neu / New
- Neuere LevelControl-Sensoren werden erkannt (Bluetooth-Dienst 0x0A00).
  Newer LevelControl sensors are detected (Bluetooth service 0x0A00).
