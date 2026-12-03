# Living Fantasy World

> **Live in a world, not play through a world.**

A long-term game concept about inhabiting an expansive, peaceful, cozy, and whimsical fantasy world. The player is not a chosen hero or the center of the world's story. They are one person among many, free to build a life within a world that continues to exist beyond them.

**Project status:** World foundation / pre-production  
**Working title:** Living Fantasy World  
**Repository:** `living-fantasy-world`

## Vision

Create an entire fantasy world that players can genuinely live in—not merely a medieval-looking backdrop for a quest-driven RPG.

The world should feel worth exploring and, just as importantly, worth returning home to. A player may become a craftsperson, merchant, farmer, scholar, adventurer, innkeeper, or something else. They may also choose a quiet life without pursuing a grand ambition.

There is no required heroic destiny. Everyday life is a valid way to play.

## Current design pillars

1. **A Living World** — The world and its inhabitants have lives and activities that do not depend on the player.
2. **A Life of Your Own** — Players define their identity, work, relationships, and personal goals.
3. **A Living Civilization** — Settlements, cultures, trade, and social systems connect across the world.
4. **Everyday Magic** — Magic is part of nature and ordinary life, not exclusively a combat tool.
5. **Endless Possibilities** — There is no single correct life path or mandatory route through the experience.

## Current world direction

| Category | Current decision |
|---|---|
| Scope | One connected fantasy planet as the primary world |
| World style | Hybrid Fantasy: grounded daily life with genuinely wondrous elements |
| Atmosphere | Peaceful, Cozy, and Whimsical |
| Civilization | Medieval + Magic |
| Player identity | Nobody in Particular |
| Peoples and species | Classic fantasy peoples plus original creations |
| Social arrangement | Integrated World: different peoples commonly share settlements |
| Magic origin | Natural Magic |
| Geography | Hybrid: coherent natural foundations with fantastical features |
| World scale | Vast: immense planet with distant, distinct, and not fully known regions |
| Major continents | Eight, broadly distributed around the planet and separated by oceans |
| Major oceans | A few vast major oceans; exact number and arrangement TBD |
| Climate | Earth-like baseline climate zones with naturally occurring fantastical anomalies |
| Seasons | Four seasons (Spring, Summer, Autumn, Winter), with regional variation |
| Day and night | Earth-like sunrise/daylight/sunset/night cycle, with possible local or regional anomalies |
| Sun and moons | One sun and two moons; one moon appears noticeably larger; other details TBD |
| Night sky | Familiar stars and star patterns, with possible fantastical phenomena; specific details TBD |

See [World Identity](docs/01-world-identity.md), [World Structure](docs/06-world-structure.md), [Society & Peoples](docs/02-society-and-peoples.md), and [Natural Magic](docs/03-natural-magic.md).

## Design principles

- The world does not exist for the player; the player exists within the world.
- Ordinary activities should be meaningful, not filler between quests.
- Doing nothing ambitious must remain a valid way to play.
- Species should not be reduced to stereotypical roles or stat bonuses.
- Magic should enrich daily life without making every craft, profession, or human activity obsolete.
- Distinguish confirmed decisions from proposals and unanswered questions.
- Build depth deliberately; do not attempt to simulate everything at once.

## Documentation map

```text
living-fantasy-world/
├── README.md
├── docs/
│   ├── 01-world-identity.md
│   ├── 02-society-and-peoples.md
│   ├── 03-natural-magic.md
│   ├── 04-game-design-pillars.md
│   ├── 05-open-questions.md
│   └── 06-world-structure.md
└── decisions/
    ├── ADR-001-world-direction.md
    ├── ADR-002-integrated-society.md
    ├── ADR-003-natural-magic.md
    ├── ADR-004-planetary-world.md
    ├── ADR-005-hybrid-geography.md
    ├── ADR-006-vast-world-scale.md
    ├── ADR-007-eight-continents.md
    ├── ADR-008-broadly-dispersed-continents.md
    ├── ADR-009-few-vast-major-oceans.md
    ├── ADR-010-earth-like-climate-with-fantastical-anomalies.md
    ├── ADR-011-four-seasons-with-regional-variation.md
    ├── ADR-012-earth-like-day-night-with-local-anomalies.md
    ├── ADR-013-two-moons.md
    ├── ADR-014-one-sun.md
    ├── ADR-015-asynchronous-world-library-proposal.md
    └── ADR-016-hybrid-night-sky.md
```

## Development approach

This repository currently documents the concept and world foundations. It does not define a final production scope, engine, technical architecture, combat model, crafting economy, or release plan.

New subjects should be designed incrementally and recorded in the relevant document. Important changes to established direction should be recorded as decision updates rather than silently overwriting the project's history.

## Status legend

- **Confirmed** — Explicitly selected as project direction.
- **Proposed** — A design suggestion that has not been approved.
- **TBD** — Not decided yet.
- **Out of scope for now** — Intentionally postponed.

## Next design topics

1. World geography and structure.
2. Peoples, species, biology, and cultures in greater detail.
3. Natural Magic: rules, expressions, limitations, and relationship with life.
4. Civilizations, settlements, and everyday institutions.
5. World simulation and player-life systems.
6. Single-player experience and the proposed asynchronous World Library.
