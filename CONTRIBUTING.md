# Meehelpen

Fijn dat je mee wilt denken. Een fout of idee begint als [issue](https://github.com/RousseauZ/PHILIPS-PureProtect-3200-serie-AC3220-10-HA-integration/issues/new/choose); bij een grotere wijziging eerst even overleggen voordat je gaat bouwen.

## Wat past hier

- De integratie is gebouwd en gemeten op de AC3220/10. Een ander model komt er alleen bij met metingen op dat apparaat.
- Gemeten, niet geraden: nieuw gedrag van het apparaat komt met een meting in [docs/metingen.md](docs/metingen.md).
- Een functie hoort alleen in de integratie als het apparaat die lokaal aanbiedt.

## Tests draaien

```bash
# Protocollaag, op elke Python vanaf 3.11
python3 -m pytest tests/airlink

# Alles, in een omgeving met Python 3.14, Home Assistant en pytest-homeassistant
uv venv --python 3.14 && uv pip install homeassistant pytest-homeassistant
.venv/bin/python -m pytest tests
```

Een pull request moet beide laten slagen. GitHub draait ze ook zelf.

## Afspraken

- Zet geen echte IP-adressen, MAC-adressen of id's van een apparaat in code, tests, documentatie of issues. Gebruik voorbeeldadressen uit `192.0.2.0/24`.
- Opmerkingen in de code zijn korte regels van één zin.
- Verander `version` in `manifest.json` alleen voor een nieuwe versie: GitHub maakt dan automatisch een release.
- De regels voor de opmaak staan in `pyproject.toml`.
