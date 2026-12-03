# ADR-015: Asynchronous Online World Library (Proposed)

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

The game is intended to be a **single-player experience** set in a vast world. The scale of the world creates an opportunity for players to benefit from discoveries made by other people without turning the game into a real-time multiplayer experience.

The inspiration is the asynchronous social layer seen in games such as Death Stranding: one player's actions or discoveries can leave information that other players encounter later.

## Proposed direction

Explore an online service provisionally called the **World Library**: a shared archive where player discoveries can be recorded and browsed in-game.

A discovery may be stored with attribution to the player who submitted it. Other players could then access the record through an in-game interface, giving the world a shared body of knowledge built from many separate single-player journeys.

The intended distinction is:

- The core game remains single-player.
- Players do not need to meet or interact in real time.
- Discoveries may be shared asynchronously through the World Library.
- The library is a shared record of player discoveries, not a requirement to follow other players or compete with them.

## Status and boundaries

This is a proposed direction, not a finalized feature specification or technical architecture.

The following remain undecided:

- What qualifies as a discovery and which discovery types can be submitted.
- Whether submissions are automatic, player-selected, or a combination.
- What attribution looks like (character name, account name, or another identity).
- Whether records are permanent, editable, moderated, or subject to expiration.
- How players browse, search, filter, and verify discoveries.
- Whether discoveries include coordinates, maps, descriptions, images, or other data.
- How the system handles spoilers, inaccurate information, abuse, and inappropriate submissions.
- Whether the World Library is the only online feature.
- Server architecture, data storage, privacy, security, costs, and offline behavior.

## Rationale

This direction may make a vast world feel indirectly inhabited by the journeys of many players while preserving the solitude, pacing, and personal agency of a single-player game.

The World Library should enrich exploration without making the player feel that they must consult it, contribute to it, or keep up with other players.
