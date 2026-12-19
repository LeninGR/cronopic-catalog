# cronopic-catalog

Curated catalog data for the **Cronopic** app — a Simkl client for movies, TV shows and anime.

## Files

- `mcu-catalog.json` — the Marvel Cinematic Universe catalog: **122 timeline rows** (phases, chronological order, Earth IDs) and **47 multiverse rows** (20 universes). Every row carries its real Simkl ID, poster path and release year.

- `dcu-catalog.json` — the DCU ("El Orden de DC") catalog: **7 chapter/timeline rows** (Chapter 1: Gods and Monsters, in chronological order) and **116 multiverse rows** (30 Elseworlds universes). Every row carries its real Simkl ID, poster path and release year.

- `starwars-catalog.json` — the Star Wars ("El Orden de Star Wars") catalog: **43 canon rows** (6 eras, from The High Republic to the Rise of the First Order, in chronological order) and **13 expansion rows** (4 universes: Visions, Legends, LEGO Star Wars and Game Shows). Every row carries its real Simkl ID, poster path and release year.

- `resident-evil-catalog.json` — the **Resident Evil** saga (no phases/eras): **6 independent universes** with **15 rows**. The Timeline holds `RE_ANDERSON` (Paul W.S. Anderson / Milla Jovovich cycle, 6 films); the Multiverso tab holds the animated game canon, the shorts and animated specials, the 2021 reboot, the live-action series and the 2026 reboot. Every row carries its verified Simkl ID and poster; there is no `hasScenes` column (the post-credits badge comes from the app's community index).

- `alien-catalog.json` — the **Alien** saga (no phases/eras): **3 universes** with **14 rows** — the main canon (prequels + saga + Romulus, in chronological order), the Alien: Earth continuity (the series plus the four films it shares, duplicated on purpose) and the Alien vs. Predator crossover. `tab` (CHRONOLOGY | MULTIVERSE) drives the app's Cronología | Multiverso switch.

- `blade-runner-catalog.json` — the **Blade Runner** saga: a single universe (`worlds[].tab = CHRONOLOGY`) with **7 rows** in chronological order (Blade Runner 1982, the three 2017 shorts, Black Lotus, 2049 and the 2099 series). Its chip in the app shows only the Timeline option.

- `hellraiser-catalog.json` — the **Hellraiser** saga: **4 universes** and **11 rows**. The Timeline holds the original saga in two universes — `HELLRAISER_ORIGINAL` (Hellraiser 1987, Hellbound 1988, Hellraiser III 1992, Bloodline 1996) and `HELLRAISER_KIRSTY` (Hellseeker 2002, Kirsty's return) — flattened into one rail in that order; the Multiverso tab holds the two unrelated universes `HELLRAISER_STANDALONE` (Inferno, Deader, Hellworld, Revelations, Judgment) and `HELLRAISER_REBOOT` (2022).

- `predator-catalog.json` — the **Predator** saga: **2 universes**, **9 rows**. The Timeline holds `PREDATOR_CANON` (Prey 2022, Predator: Killer of Killers 2025, Predator 1987, Predator 2 1990, The Predator 2018, Predators 2010, Predator: Badlands 2025) in that order; the Multiverso tab holds `PREDATOR_AVP_CROSSOVER` (Alien vs. Predator 2004, Aliens vs. Predator: Requiem 2007).

- `middle-earth-catalog.json` — the **Middle-earth** saga: **3 universes**, **12 rows**. The Timeline holds `MIDDLE_EARTH_JACKSON` (Peter Jackson / New Line continuity: The War of the Rohirrim 2024, the three Hobbit films, The Hunt for Gollum 2027 and the three Lord of the Rings films, in the owner's order); the Multiverso tab holds `MIDDLE_EARTH_SERIES` (The Rings of Power, SHOW) and `MIDDLE_EARTH_CLASSIC_ANIMATION` (The Hobbit 1977, The Lord of the Rings 1978, The Return of the King 1980).

- `harry-potter-catalog.json` — the **Harry Potter** (Wizarding World) saga: **2 universes**, **12 rows**. The Timeline holds `WIZARDING_WORLD_FILMS` (the three Fantastic Beasts films, then the eight Harry Potter films, in the owner's order); the Multiverso tab holds `WIZARDING_WORLD_SERIES` (HBO series / reboot, 2026, SHOW — no Simkl ficha yet, the row renders without navigating).

- `terminator-catalog.json` — the **Terminator** saga: **5 universes**, **12 rows**. The Timeline holds `TERMINATOR_ORIGINAL` (The Terminator 1984, Terminator 2 1991, Terminator 3 2003, Terminator Salvation 2009); the Multiverso tab holds `TERMINATOR_SCC` (The Terminator, Terminator 2 and The Sarah Connor Chronicles, SHOW), `TERMINATOR_GENISYS` (2015), `TERMINATOR_DARK_FATE` (The Terminator, Terminator 2 and Dark Fate 2019) and `TERMINATOR_NETFLIX_ANIME` (Terminator Zero 2024, ANIME).

- `monsterverse-catalog.json` — the **MonsterVerse** saga: a single universe (`worlds[].tab = CHRONOLOGY`) with **8 rows** in the owner's order: Kong: Skull Island 2017, Skull Island 2023 (ANIME, `anime_type: tv`), Godzilla 2014, Monarch: Legacy of Monsters 2023 (SHOW), Godzilla: King of the Monsters 2019, Godzilla vs. Kong 2021, Godzilla x Kong: The New Empire 2024 and Godzilla x Kong: Supernova 2027. Its chip in the app shows only the Timeline option.

- `godzilla-catalog.json` — the **Godzilla** universe (first-class, eras like Star Wars): **4 eras** and **35 timeline rows** in the owner's order — Showa (`SHOWA`, 15 rows, 1954–1975), Heisei (`HEISEI`, 7 rows, 1984–1995), Millennium (`MILLENNIUM`, 6 rows, 1999–2004) and Reiwa (`REIWA`, 7 rows: Shin Godzilla 2016, the anime trilogy 2017–2018 with `type: ANIME` split as `(S1 Ep1..3)`, Godzilla Singular Point 2021 with `type: ANIME`, Godzilla Minus One 2023 and Godzilla Minus Zero 2026) — plus **4 multiverse rows** across **3 universes** (`Hanna-Barbera (1978)`, `TriStar (1998)` with the film and the series, and `Chibi (2023)` with `type: ANIME`). This universe catalog carries `type: ANIME` rows (like the multiverse sagas). Every row carries its verified Simkl ID and poster. The three Reiwa anime-trilogy rows also carry an optional absolute `posterUrl` pointing to their own covers under `posters/` (`posters/godzilla-planet-of-the-monsters.webp`, `posters/godzilla-city-on-the-edge-of-battle.webp`, `posters/godzilla-the-planet-eater.webp`); `poster` stays as the Simkl fallback.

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

## Multiverse saga schema (v1)

The multiverse sagas use **one self-contained catalog file per saga** at the
repository root (like `mcu-catalog.json`, `dcu-catalog.json` and
`starwars-catalog.json`): `resident-evil-catalog.json`, `alien-catalog.json`, `blade-runner-catalog.json`, ...
There is no index/manifest: the app ships the saga registry (id, labels and file
name) in its generated seed, fetches each saga's file directly from `main`, and
caches each one separately. A saga with no phases or eras is a list of
independent universes (`worlds`) and works (`items`).

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-15T00:00:00.000Z",
  "saga": { "id": "ALIEN", "label": { "es": "Alien", "en": "Alien" } },
  "worlds": [
    {
      "id": "ALIEN_MAIN_CANON",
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

- `saga` — the saga the file belongs to (`id` + per-language label). The app rejects a file whose `saga.id` does not match the saga it fetched it for.
- `worlds[]` — display order of the sections inside the saga. `tab` is `CHRONOLOGY` (the saga's main canon, in the order rows are listed) or `MULTIVERSE` (alternate continuities and crossovers). A saga with at least one `CHRONOLOGY` world shows a Cronología | Multiverso segmented button; a saga without one (Resident Evil) lists all its worlds plainly.
- `items[]` — the works; their display order inside a world is the array order. `world` must exist in `worlds[]`. A title shared by two universes (Alien in the main canon and in the Alien: Earth continuity) is listed once per world on purpose.
- `simklId` is OPTIONAL in the schema: leave it out (or empty) when no Simkl ficha has been verified; such a row still renders but the app cannot open a detail screen for it. Every current row has a verified id.
- `type` is `MOVIE`, `SHOW` or `ANIME`.
- `poster` is optional (`https://simkl.in/posters/{poster}_m.webp`).
- There is no `hasScenes` column: the post-credits badge is painted from the app's community index, never from catalog data.

## How it is generated

Produced by the capture tooling in the Cronopic app repository (`tools/mcu-catalog/` for MCU, `tools/dcu-catalog/` for DCU, `tools/starwars-catalog/` for Star Wars and `tools/multiverse-catalog/` for the Multiversos chip): the curated structure (phases/blocks/eras, universes, order) is authored there, and every Simkl ID + poster is resolved once against the Simkl API and verified by title + year. `tools/multiverse-catalog/generate-bundled.mjs` emits the app's offline seed and the per-saga hosted files (`tools/multiverse-catalog/hosted/`, copied here) from the same curated source.

This repository exists so the app can fetch the whole catalog with a **single request** instead of resolving hundreds of IDs at runtime.

## Sources

- Chronology structure: [elordendemarvel.com](https://elordendemarvel.com)
- Media metadata and images: [Simkl](https://simkl.com)
