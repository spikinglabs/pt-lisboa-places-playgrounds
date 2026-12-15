# pt-lisboa-places-playgrounds

**Lisbon playgrounds.** Public playgrounds in the municipality of Lisbon, from the city's
own register. Part of [Wayfacts](https://github.com/spikinglabs/wayfacts-catalog): open data
that makes life decisions in Europe easier.

- **Decision it helps with:** where to take children to play near where you are.
- **Status:** set up, **not collecting yet**. The city's data host answers `robots.txt` with
  HTTP 403, which gleanyard reads as "do not fetch". See
  [`evidence/cml-parques-infantis`](evidence/cml-parques-infantis/).
- **Source:** [Parques Infantis](https://dados.gov.pt/en/datasets/parques-infantis/), Câmara
  Municipal de Lisboa.
- **Licence of the data:** [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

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
