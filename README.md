# pt-lisboa-places-playgrounds

**Lisbon playgrounds.** Public playgrounds in the municipality of Lisbon, from
OpenStreetMap. Part of [Wayfacts](https://github.com/spikinglabs/wayfacts-catalog): open data
that makes life decisions in Europe easier.

- **Decision it helps with:** where to take children to play near where you are.
- **Status:** set up and tested (344 playgrounds on 2026-12-15). Collection starts when the
  owner enables the source.
- **Source:** [OpenStreetMap](https://www.openstreetmap.org/), `leisure=playground` inside the
  Lisboa municipality boundary, without playgrounds mapped as private. Read once a week
  through Geofabrik's [Postpass](https://postpass.geofabrik.de/) service.
- **Licence of the data:** © OpenStreetMap contributors,
  [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). This dataset is a derivative
  database and is offered under the same licence. See
  [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).
- **Good to know:** about four in ten playgrounds have no name in OpenStreetMap. Every record
  has a position and a link back to the map object (`source_ref`), where anyone can add what
  is missing.
- The city's own register (CC0) is set up in `sources/cml-parques-infantis.yaml` but retired:
  its host does not allow automated fetching. See `evidence/cml-parques-infantis/`.

## How it works

This is a [gleanyard](https://github.com/kausalflow/gleanyard) project. A scheduled GitHub
Actions run reads the source, checks every record against `schema.yaml`, and commits the
export, `status.json` and the DataHerb metadata. No model runs in scheduled collection.

```
schema.yaml            the contract every record meets
research.md            the idea and scope
sources/<id>.yaml      one file per source (delivery + extract + rights)
evidence/              the terms and licence read for each source
exports/               the rights-filtered public export
status.json            health report, written by every scheduled run
```

```bash
pip install gleanyard
gleanyard validate
gleanyard collect
gleanyard export
```

## Naming

Wayfacts repos are named `{country}-{place}-{domain}-{subject}`: ISO 3166 two-letter country
code, the place in its local spelling, one domain from a fixed list (`events`, `places`,
`costs`, `housing`, `mobility`, `childcare`, `health`, `environment`), then the subject. The
same parts are GitHub topics (`country-pt`, `place-lisboa`, `domain-places`).

## Secrets

This repo is public and holds no secrets. Collection needs none. The optional `repair` and
`research` workflows stay off until an API key is added under **Settings → Secrets**; keys
never go into files.
