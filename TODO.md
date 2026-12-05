# Theros Campaign — TODO

Last updated: 2026-12-04. Planned features are unchecked. See DEVELOPMENT.md for project requirements and architecture. Chat prototypes are not implemented features.

## Current baseline

- [x] Deploy a working initiative tracker on GitHub Pages (reported working on phone).
- [x] DM login, start/stop listening, clear initiative, and DM-only visibility controls (present in available source).
- [x] Public custom-name initiative submissions and real-time sorted list (present in available source).
- [ ] Complete multiplayer and mobile regression testing, including private enemy identities and DM permissions.

- [x] DM manual initiative ordering (reported working).
- [x] Player HP and encounter ownership implemented; live testing pending.
- [x] Canonical firestore.rules.txt committed; DM reported publishing rules.
- [x] Dedicated display.html and DM-only launch button committed; live testing pending.
- [ ] Test HP permissions, persistence, clearing, TV synchronization and fullscreen.

## Next: saving throws

- [ ] Repair homepage Combat link and verify navigation in both directions.
- [ ] Add DM saving throw requests with save type and DC.
- [ ] Allow players to submit their physical dice roll totals from their phones.
- [ ] Show submitted and pending rolls, success/failure and totals on the appropriate tracker views.
- [x] Agree on targeting, resubmissions until locked, DM outcome overrides, private DC, public results and clearing behavior.

## Character infrastructure and initiative integration

- [ ] Store character information, health, abilities and resources, including spell slots, inspiration dice and other character-specific resources.
- [ ] Allow users submitting initiative to choose either a custom name or an existing character from the Characters tab.
- [ ] When an existing character is selected, load their stored resources.
- [ ] Agree on secure player-to-character association before allowing character-specific writes.
- [ ] Add an End Turn button that advances initiative and highlights the next combatant for everyone.
- [ ] Track rounds and wrap initiative to the first combatant when appropriate.

## Player combat interface

- [ ] Display a player's available actions on their phone when their turn begins.
- [ ] Show an off-turn interface: “It's someone else's turn, try preparing yours while you wait.” Allow reviewing abilities and resources.
- [ ] Provide full descriptions of spells, attacks and abilities through tooltips (hover on desktop, tap on mobile), subject to content licensing.
- [ ] Track action, bonus action and reaction availability across turns, with resets at appropriate points in combat.
- [ ] Keep appropriate reactions accessible outside the player's turn.
- [ ] Track character resource expenditure with DM override; agree on automation details before implementing.

## DM combat interface

- [ ] Display an easy-to-read list of characters and their available resources to the right of initiative on wide layouts; adapt for the DM phone.
- [ ] Allow the DM to assign damage to characters and update current health.
- [ ] Display player character health publicly while keeping monster health private to the DM.
- [ ] Provide a private mobile DM interface for encounter controls and saving throw requests.
- [ ] Store reusable monster stat blocks and display the active monster's card with stats, attacks, abilities and private health.
- [ ] Track individual monsters independently when they share a stat block.

## Shared TV display

- [x] Create a public display suitable for a computer broadcasting to the TV, separate from private DM controls (committed; live testing pending).
- [ ] Show initiative, current turn, round, shared saving throw tracker and player health without revealing private DM information.
- [ ] Synchronize the public display, DM phone and individual player phones in real time.

## Rules library (approach to verify)

- [ ] Investigate structured 2024 SRD rules data for spell, attack and ability descriptions; prefer a locally stored, openly licensed dataset over runtime scraping.
- [ ] Verify edition, coverage, license and attribution before importing any dataset.
- [ ] Determine appropriate handling of non-SRD Theros, expansion and homebrew abilities.

## Implementation and visual requirements

- [ ] Keep combat state and character resources synchronized across devices through Firebase.
- [ ] Preserve DM-only permissions and concealed combatant names; enforce access through database rules.
- [ ] Ensure combat interfaces remain usable on mobile devices and desktop/TV.
- [ ] Keep all visual assets easily replaceable; separate artwork, theme and layout from combat logic.
- [ ] Centralize shared colors, fonts and styles; agree on asset folder organization before migration.
- [ ] Keep hosting free where practical and flag potential costs before changes.
- [ ] Maintain DEVELOPMENT.md and TODO.md as the project evolves.

## Deferred

- Interactive battle maps and turn-based token movement. Continue using manual battle maps for now.


### Saving throw implementation (2026-12-04)
Committed initial end-to-end saving throws: two-column DM request panel, private DC, targeted owned-player roll popup, resubmissions, DM roll edits and outcome overrides, lock/reopen/clear, TV Saved/Failed groups. Existing firestore.rules.txt unchanged. DM browser resolves submissions; live browser and permissions testing pending. Initiative removal and conditional submission button also committed. Clearing initiative clears active saves. Public totals and outcomes may permit DC inference.


- NPC initiative now supports DM-only HP in privateInitiative and public friendly/unfriendly name colors; reveal/hide preserves private HP. Live verification pending. Active turn rotation reconciles late arrivals; DM saves use Pass/Fail.


### Vida character prototype
- [x] Commit initial Vida sheet and homepage navigation.
- [ ] Review layout and confirm uncertain character data.
- [ ] Verify rules sources and populate descriptions.
- [ ] Reuse character data in combat interface.


### Shared character combat library
- [x] Shared character data and initial action/bonus action/reaction lists beneath initiative committed.
- [ ] Verify live character matching, mobile layout and dropdown behavior.
- [ ] Verify exact rules descriptions, weapon proficiencies and Spellfire Flare.
- [ ] Add remaining characters and agree resource tracking.
