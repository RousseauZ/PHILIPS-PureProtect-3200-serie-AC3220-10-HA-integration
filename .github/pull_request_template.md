## Wat verandert er

## Hoe is het getest

- [ ] `python3 -m pytest tests/airlink` slaagt
- [ ] De volledige suite slaagt in een omgeving met Home Assistant
- [ ] Een nieuw gedrag van het apparaat is gemeten en staat in `docs/metingen.md`

## Controle

- [ ] Geen echte IP-adressen, MAC-adressen of id's in code, tests of documentatie (gebruik `192.0.2.x`)
- [ ] `version` in `manifest.json` is niet gewijzigd, want dat start een release
