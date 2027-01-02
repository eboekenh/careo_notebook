# Dance Notes

A notebook for choreographies, organised in counts of eight. The interface is available in Turkish and German.

## Why

Notes about a choreography quickly become unclear, because several parts of the body move at the same time. Dance Notes separates them by count and by body part.

## Features

- Sections of eight counts that can be added, sorted and deleted
- One row per body part, with own rows such as head or shoulders
- Metronome with adjustable tempo
- Export as PDF
- Backup and import as a JSON file

## Decisions

- **Counts of eight as the basic unit:** this is how dancers count and rehearse.
- **Data stays in the browser:** there is no account. The JSON file moves a choreography to another device.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://127.0.0.1:8000. Everything is in `index.html`.
