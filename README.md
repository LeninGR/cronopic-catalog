# cronopic-catalog

Curated catalog data for the **Cronopic** app — a Simkl client for movies, TV shows and anime.

## Files

- `mcu-catalog.json` — the Marvel Cinematic Universe catalog: **122 timeline rows** (phases, chronological order, Earth IDs) and **47 multiverse rows** (20 universes). Every row carries its real Simkl ID, poster path and release year.

- `dcu-catalog.json` — the DCU ("El Orden de DC") catalog: **7 chapter/timeline rows** (Chapter 1: Gods and Monsters, in chronological order) and **116 multiverse rows** (30 Elseworlds universes). Every row carries its real Simkl ID, poster path and release year.

- `starwars-catalog.json` — the Star Wars ("El Orden de Star Wars") catalog: **43 canon rows** (6 eras, from The High Republic to the Rise of the First Order, in chronological order) and **13 expansion rows** (4 universes: Visions, Legends, LEGO Star Wars and Game Shows). Every row carries its real Simkl ID, poster path and release year.

- `multiverse-catalog.json` — the **sagas without phases/eras** catalog (the app's "Multiversos" hub chip): **6 independent universes** of Resident Evil — Paul W.S. Anderson's cycle, the animated game canon, the shorts and animated specials, the 2021 reboot, the live-action series and the 2026 reboot — with **15 rows** (films, animated features, shorts and series). There is no connection between those groups and **every reboot is its own universe**, so each one is a separate entry in `worlds[]`. Every row carries its verified Simkl ID and poster. `simklId` stays OPTIONAL in the schema for rows without a verified ficha (they render but cannot open a detail screen). This catalog is the home for any future saga without phases/eras: adding a universe is a catalog edit, never an app release.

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

## Multiverse schema (v1)

`multiverse-catalog.json` does NOT use `timeline`/`multiverse`: it lists sagas
that have no phases or eras, where every continuity and every reboot is an
independent universe, so it carries one display-order registry and a flat item
list.

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-14T00:00:00.000Z",
  "worlds": [
    { "id": "RE_ANDERSON", "label": { "es": "Resident Evil (Paul W.S. Anderson)", "en": "Resident Evil (Paul W.S. Anderson)" } },
    { "id": "RE_REBOOT_2021", "label": { "es": "Resident Evil (Reboot 2021)", "en": "Resident Evil (2021 Reboot)" } }
  ],
  "items": [
    {
      "world": "RE_ANDERSON",
      "simklId": "55060",
      "title": "Resident Evil",
      "type": "MOVIE",
      "year": 2002,
      "poster": "82/8226212d560588e22",
      "hasScenes": true
    }
  ]
}
```

- `worlds[]` — the independent universes, in display order (one section each inside the Multiversos chip). Labels are data (per language), never app strings. A reboot is a world of its own, never a row inside another world.
- `items[]` — the works. Their display order inside a world is the array order; `world` must exist in `worlds[]`.
- `simklId` is OPTIONAL in the schema: leave it out (or empty) when no Simkl ficha has been verified. Such a row still renders (title, year, type) but the app cannot open a detail screen for it. (Every current Resident Evil row has one.)
- `type` is `MOVIE`, `SHOW` or `ANIME` (the animated Resident Evil canon lives in Simkl's anime index under its Japanese title, `Biohazard: ...`).
- `poster` is optional (same `https://simkl.in/posters/{poster}_m.webp` rule as the other catalogs).

## How it is generated

Produced by the capture tooling in the Cronopic app repository (`tools/mcu-catalog/` for MCU, `tools/dcu-catalog/` for DCU, `tools/starwars-catalog/` for Star Wars and `tools/multiverse-catalog/` for the Multiversos chip): the curated structure (phases/blocks/eras, universes, order) is authored there, and every Simkl ID + poster is resolved once against the Simkl API and verified by title + year. `tools/multiverse-catalog/generate-bundled.mjs` also emits the app's offline seed from the same file.

This repository exists so the app can fetch the whole catalog with a **single request** instead of resolving hundreds of IDs at runtime.

## Sources

- Chronology structure: [elordendemarvel.com](https://elordendemarvel.com)
- Media metadata and images: [Simkl](https://simkl.com)
