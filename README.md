# Aquariumplanten

[Nederlands](#nederlands) · [English](#english)

---

## Nederlands

Eenvoudige database voor aquariumplanten, vissen, inspecties, taken en foto's.
Eén bestand, alleen de Python-standaardbibliotheek, data in SQLite. Geen account,
geen cloud: alles blijft op je eigen machine. Interface in het Nederlands en Engels.

Broncode: <https://github.com/juant07/Aquarium-Database>

> **Gemaakt met [Opencode](https://opencode.ai) (model Big Pickle)**, een
> AI-codingassistent. De code is in samenspraak met de eigenaar geschreven en
> getest op Linux, Windows (via Wine) en in Docker.

### Wat het doet

- Planten en vissen met foto, link, plaats in de bak, herkomst en "bij wie gehaald".
- Filteren op **plaats in de bak** en **land** met dropdowns, over je hele lijst
  (niet alleen de zichtbare pagina).
- Aantal per plant/vis en aankoop-/verkoopprijs per stuk; de bak toont betaald,
  ontvangen en saldo (inclusief bedragen uit het logboek).
- Logboek met gebeurtenissen (aankoop, verkoop, sterfte, snoeien, waterwissel, schoonmaak,
  overig) en een apparatuurlijst (merk, aantal, vermogen, aankoopdatum, notitie).
- Statistieken met min/gemiddelde/max over 30, 90 of 365 dagen.
- Per aquarium instelbaar of je metingen doet en hoe vaak (elke N dagen);
  de badge en de herinnering volgen die frequentie.
- Water-inspecties (GH, KH, temp, pH, NO₂, NO₃, PO₄, CO₂) met mini-grafiekjes van het verloop.
- Onderhoudstaken met interval en een dagelijkse push/herinnering; waterwissel-taken tonen
  meteen hoeveel liter dat is bij het ingestelde volume en percentage.
- Foto's worden in de browser verkleind (max. 1600 px) vóór upload.
- Verwijderen is 30 dagen terug te draaien; de nachtelijke backup bewaart de laatste 7 dagen.
- Alles tweetalig (NL/EN), ook de pushberichten.

### Snel starten

#### Docker (kant-en-klaar image)

```bash
mkdir -p data
docker compose pull
docker compose up -d --no-build
```

Daarna: <http://ip-van-de-server:8377>

Je data staat in `data/` (`plants.db` + `photos/`) — die map is meteen je backup.
Bijwerken: `docker compose pull && docker compose up -d --no-build`.

#### Docker (zelf bouwen)

```bash
mkdir -p data
docker compose up -d --build
```

#### Windows

Download **`aquarium-exe.zip`** van de
[releases-pagina](https://github.com/juant07/Aquarium-Database/releases/latest),
pak hem uit en dubbelklik `Aquarium.exe`. Zie `instructies.txt` voor de rest.

De exe zit bewust **niet** in deze repo (9 MB die bij elke wijziging in de
git-historie zou belanden). Zelf bouwen op Windows kan met `build_exe.bat`.

#### Linux / Raspberry Pi / NAS

```bash
python3 plants.py
```

Er is niets te installeren; alleen Python 3.12 of lager (het gebruikt de
`cgi`-module, die in Python 3.13 verdwenen is).

### Configuratie

| Wat | Hoe |
|---|---|
| Poort | 8377 (aanpassen: publish-regel in `docker-compose.yml`) |
| Taal | rechtsboven in de app, of `?lang=en`; keuze wordt een jaar onthouden |
| Tijdzone | `TZ` in `docker-compose.yml` (bepaalt o.a. de ochtendmelding) |
| Meldingen | `notify.json` in de datamap (naast `plants.db`), zie hieronder; `"lang"` kiest NL/EN voor de pushberichten |
| Zoekbronnen | uitklapbaar **Instellingen: zoeksites** bovenaan de pagina, of `sites.json` in de datamap |
| Backup | elke nacht automatisch in `backups/` (7 stuks bewaard) + **Backup downloaden** in het instellingenblok |
| Export | **CSV exporteren** in het instellingenblok (`;`-gescheiden, Excel-vriendelijk) |
| Volume / waterwissel | per bak liters en waterwissel-% instellen in het instellingenblok (leeg = 30%) |

#### Zoeksites

Bovenaan elke pagina zit **Instellingen: zoeksites** (uitklappen). Daar kies je per
soort (planten/vissen) welke sites in welke volgorde doorzocht worden, en pas je de
basis-URL's aan. Beschikbaar: `aquainfo` en `flowgrow`.

Lukt een site niet (verkeerde URL, 403, timeout), dan gaat de app automatisch door
naar de volgende bron en meldt dit bij het zoeken, bijvoorbeeld
`Flowgrow: kon niet doorzocht worden (HTTP 403)`.

Dezelfde instellingen staan in `sites.json` in de datamap:

```json
{
  "plant": ["flowgrow", "aquainfo"],
  "vis": ["aquainfo", "flowgrow"],
  "urls": {"aquainfo": "https://aquainfo.nl", "flowgrow": "https://www.flowgrow.de"}
}
```

Bestand weggooien = terug naar de standaard. Onbekende namen en ongeldige URL's
worden genegeerd.

#### Meldingen (optioneel)

Zonder configuratie werkt alles behalve pushberichten. Zet een `notify.json`
in de datamap met een ntfy-kanaal:

```json
{
  "lang": "nl",
  "ntfy": { "server": "https://ntfy.sh", "topic": "kies-een-eigen-onderwerp" }
}
```

of met Home Assistant:

```json
{
  "lang": "nl",
  "ha": {
    "url": "http://192.168.1.10:8123",
    "token": "LONG-LIVED-TOKEN",
    "services": ["mobile_app_jouw_toestel"]
  }
}
```

`homeassistant.local` werkt niet in een Docker-container (geen mDNS): gebruik
het IP-adres of `extra_hosts` in `docker-compose.yml`. Zet `chmod 600` op het
bestand: er staat een token in.

### Data en backup

- `plants.db` — alle planten, vissen, aquaria, taken en inspecties
- `photos/` — geüploade foto's
- Backup = die twee kopiëren (Docker: de hele `data/`-map)

### Ontwikkelen

- Geen dependencies, geen build-stap: `python3 plants.py`
- `AGENTS.md` bevat interne notities en staat bewust niet in deze repo
- De container-image wordt door GitHub Actions gebouwd en naar
  `ghcr.io/juant07/aquarium` gepusht (`.github/workflows/docker.yml`)

---

## English

A small database for aquarium plants, fish, inspections, tasks and photos.
One file, Python standard library only, data in SQLite. No account, no cloud:
everything stays on your own machine. Interface available in Dutch and English.

Source: <https://github.com/juant07/Aquarium-Database>

> **Built with [Opencode](https://opencode.ai) (Big Pickle model)**, an
> AI coding assistant. The code was written in dialogue with the owner and
> tested on Linux, Windows (via Wine) and in Docker.

### What it does

- Plants and fish with photo, link, position in the tank, origin and "bought from".
- Filter by **position in the tank** and **country** with dropdowns, across your whole
  list (not just the visible page).
- Quantity per plant/fish and purchase/sale price each; the tank shows paid, received and
  balance (including amounts from the log).
- Log of events (purchase, sale, death, pruning, water change, cleaning, other) and an
  equipment list (brand, quantity, power, purchase date, note).
- Statistics with min/average/max over 30, 90 or 365 days.
- Water inspections (GH, KH, temp, pH, NO₂, NO₃, PO₄, CO₂) with mini trend charts.
- Maintenance tasks with an interval and a daily push reminder; water-change tasks show
  the litres for the configured tank volume and percentage.
- Photos are resized in the browser (max 1600 px) before upload.
- Deletes can be undone for 30 days; the nightly backup keeps the last 7 days.
- Everything bilingual (NL/EN), including push messages.

### Quick start

#### Docker (prebuilt image)

```bash
mkdir -p data
docker compose pull
docker compose up -d --no-build
```

Then open <http://server-ip:8377>

Your data lives in `data/` (`plants.db` + `photos/`) — that folder is your backup.
Updating: `docker compose pull && docker compose up -d --no-build`.

#### Docker (build it yourself)

```bash
mkdir -p data
docker compose up -d --build
```

#### Windows

Download **`aquarium-exe.zip`** from the
[releases page](https://github.com/juant07/Aquarium-Database/releases/latest),
unzip it and double-click `Aquarium.exe`. See `instructies.txt` (Dutch) for the rest.

The exe is intentionally **not** in this repo (9 MB that would land in the git
history on every change). To build it yourself on Windows, use `build_exe.bat`.

#### Linux / Raspberry Pi / NAS

```bash
python3 plants.py
```

Nothing to install, but use Python 3.12 or older (the app uses the `cgi`
module, which was removed in Python 3.13).

### Configuration

| Setting | How |
|---|---|
| Port | 8377 (change the publish line in `docker-compose.yml`) |
| Language | top right in the app, or `?lang=en`; remembered for a year |
| Time zone | `TZ` in `docker-compose.yml` (drives the morning digest) |
| Notifications | `notify.json` in the data folder (next to `plants.db`), see below; `"lang"` picks NL/EN for push messages |
| Search sources | expandable **Settings: search sites** at the top of the page, or `sites.json` in the data folder |
| Backup | nightly into `backups/` (7 kept) + **Download backup** in the settings block |
| Export | **Export CSV** in the settings block (`;`-separated, Excel friendly) |
| Volume / water change | set litres and water-change % per tank in the settings block (empty = 30%) |

#### Search sources

Every page has **Settings: search sites** at the top (expand it). There you pick the
sites and their order per kind (plants/fish) and edit the base URLs. Available:
`aquainfo` and `flowgrow`.

If a site cannot be searched (wrong URL, 403, timeout), the app moves on to the next
source automatically and reports it during the lookup, e.g.
`Flowgrow: could not be searched (HTTP 403)`.

The same settings live in `sites.json` in the data folder:

```json
{
  "plant": ["flowgrow", "aquainfo"],
  "vis": ["aquainfo", "flowgrow"],
  "urls": {"aquainfo": "https://aquainfo.nl", "flowgrow": "https://www.flowgrow.de"}
}
```

Delete the file to return to the defaults. Unknown names and invalid URLs are ignored.

#### Notifications (optional)

Everything works without configuration except push notifications. Drop a
`notify.json` in the data folder with an ntfy topic:

```json
{
  "lang": "en",
  "ntfy": { "server": "https://ntfy.sh", "topic": "pick-your-own-topic" }
}
```

or with Home Assistant:

```json
{
  "lang": "en",
  "ha": {
    "url": "http://192.168.1.10:8123",
    "token": "LONG-LIVED-TOKEN",
    "services": ["mobile_app_your_device"]
  }
}
```

`homeassistant.local` does not resolve inside a Docker container (no mDNS):
use the IP address or `extra_hosts` in `docker-compose.yml`. Run
`chmod 600` on the file — it contains a token.

### Data and backup

- `plants.db` — all plants, fish, tanks, tasks and inspections
- `photos/` — uploaded photos
- Backup = copy those two (Docker: the whole `data/` folder)

### Development

- No dependencies, no build step: `python3 plants.py`
- `AGENTS.md` holds internal notes and is intentionally not part of this repo
- The container image is built by GitHub Actions and pushed to
  `ghcr.io/juant07/aquarium` (`.github/workflows/docker.yml`)
