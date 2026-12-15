# cronopic-catalog

Curated catalog data for the **Cronopic** app — a Simkl client for movies, TV shows and anime.

## Files

- `mcu-catalog.json` — the Marvel Cinematic Universe catalog: **122 timeline rows** (phases, chronological order, Earth IDs) and **47 multiverse rows** (20 universes). Every row carries its real Simkl ID, poster path and release year.

- `dcu-catalog.json` — the DCU ("El Orden de DC") catalog: **7 chapter/timeline rows** (Chapter 1: Gods and Monsters, in chronological order) and **116 multiverse rows** (30 Elseworlds universes). Every row carries its real Simkl ID, poster path and release year.

- `starwars-catalog.json` — the Star Wars ("El Orden de Star Wars") catalog: **43 canon rows** (6 eras, from The High Republic to the Rise of the First Order, in chronological order) and **13 expansion rows** (4 universes: Visions, Legends, LEGO Star Wars and Game Shows). Every row carries its real Simkl ID, poster path and release year.

- `multiverse-catalog.json` — the **sagas without phases/eras** catalog (one hub chip per saga in the app): **2 sagas**, **9 independent universes** and **29 rows**. Resident Evil (6 universes, 15 rows: Paul W.S. Anderson's cycle, the animated game canon, the shorts and animated specials, the 2021 reboot, the live-action series and the 2026 reboot) and Alien (3 universes, 14 rows: the main canon — prequels + saga + Romulus — in chronological order, the Alien: Earth continuity — the series plus the four films it shares, duplicated on purpose — and the Alien vs. Predator crossover). Every row carries its verified Simkl ID and poster; there is no `hasScenes` column (the post-credits badge comes from the app's community index). The `tab` of each universe (CHRONOLOGY | MULTIVERSE) drives the Cronología | Multiverso switch of sagas that have a main chronology. This catalog is the home for any future saga without phases/eras: adding a universe or a saga is a catalog edit, never an app release.

## Schema (v1)

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-09-27T20:37:31.223Z",
  "timeline": [
    {
      "simklId": "55302",
      "title": "Iron Man",
      "phase": "PHASE_ONE",
      "chronologicalOrder": 2,
      "type": "MOVIE",
      "year": 2008,
      "poster": "82/8226212d560588e22",
      "inPhaseRegistry": true,
      "earthId": "EARTH-616"
    }
  ],
  "multiverse": [
    {
      "simklId": "270912",
      "title": "Big Hero 6",
      "universeName": "Big Hero 6 Universe",
      "earthId": "EARTH-14123",
      "releaseOrder": 1,
      "type": "MOVIE",
      "year": 2014,
      "poster": "63/6350710773ba03d4b"
    }
  ]
}
```

- `poster` is a Simkl image path — the full URL is `https://simkl.in/posters/{poster}_m.webp`.
- `type` is `MOVIE` or `SHOW`.
- `phase` is one of `PHASE_ONE` … `PHASE_SIX`.
- `earthId` values come from the curated chronology (e.g. `EARTH-616`, `EARTH-10005`, `MULTIVERSE`).

## Multiverse schema (v2)

`multiverse-catalog.json` does NOT use `timeline`/`mapping`: it lists sagas that
have no phases or eras. One hub chip per saga; inside a saga, every continuity and
every reboot is an independent universe (a *world*); each world belongs to a tab so
a saga with a main chronology can offer a Cronología | Multiverso switch.

```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-15T00:00:00.000Z",
  "sagas": [
    { "id": "RESIDENT_EVIL", "label": { "es": "Resident Evil", "en": "Resident Evil" } },
    { "id": "ALIEN", "label": { "es": "Alien", "en": "Alien" } }
  ],
  "worlds": [
    {
      "id": "ALIEN_MAIN_CANON",
      "saga": "ALIEN",
      "tab": "CHRONOLOGY",
      "label": {
        "es": "Alien (Canon Principal: Precuelas + Saga + Romulus)",
        "en": "Alien (Main Canon: Prequels + Saga + Romulus)"
      }
    }
  ],
  "items": [
    {
      "world": "ALIEN_MAIN_CANON",
      "simklId": "53624",
      "title": "Alien",
      "type": "MOVIE",
      "year": 1979,
      "poster": "55/5540326eb78928b1e"
    }
  ]
}
```

- `sagas[]` — display order of the hub chips. Labels are data (per language), never app strings. A saga's works never show inside another saga's chip.
- `worlds[]` — display order of the sections inside their saga; `saga` must exist in `sagas[]`. `tab` is `CHRONOLOGY` (the saga's main canon, in the order rows are listed) or `MULTIVERSE` (alternate continuities and crossovers). A saga with at least one `CHRONOLOGY` world shows a Cronología | Multiverso segmented button; a saga without one (Resident Evil) lists all its worlds plainly.
- `items[]` — the works; their display order inside a world is the array order. `world` must exist in `worlds[]`. A title shared by two universes (Alien in the main canon and in the Alien: Earth continuity) is listed once per world on purpose.
- `simklId` is OPTIONAL in the schema: leave it out (or empty) when no Simkl ficha has been verified; such a row still renders but the app cannot open a detail screen for it. Every current row has a verified id.
- `type` is `MOVIE`, `SHOW` or `ANIME`.
- `poster` is optional (`https://simkl.in/posters/{poster}_m.webp`).
- There is no `hasScenes` column: the post-credits badge is painted from the app's community index, never from catalog data.

## How it is generated

Produced by the capture tooling in the Cronopic app repository (`tools/mcu-catalog/` for MCU, `tools/dcu-catalog/` for DCU, `tools/starwars-catalog/` for Star Wars and `tools/multiverse-catalog/` for the Multiversos chip): the curated structure (phases/blocks/eras, universes, order) is authored there, and every Simkl ID + poster is resolved once against the Simkl API and verified by title + year. `tools/multiverse-catalog/generate-bundled.mjs` also emits the app's offline seed from the same file.

This repository exists so the app can fetch the whole catalog with a **single request** instead of resolving hundreds of IDs at runtime.

## Sources

- Chronology structure: [elordendemarvel.com](https://elordendemarvel.com)
- Media metadata and images: [Simkl](https://simkl.com)
