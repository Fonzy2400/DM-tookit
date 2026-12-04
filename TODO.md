# Theros Campaign — TODO

Planned features only. Not yet implemented.

## Initiative and character integration

- [ ] Allow users submitting initiative to choose either a custom name or an existing character from the Characters tab.
- [ ] When an existing character is selected, load their stored resources, including spell slots, inspiration dice, and other character-specific resources.
- [ ] Add an End Turn button that advances initiative and highlights the next combatant for everyone.

## Player combat interface

- [ ] Display a player's available actions on their phone when their turn begins.
- [ ] Provide full descriptions of spells, attacks, and abilities through tooltips (hover on desktop, tap on mobile).
- [ ] Track action, bonus action, and reaction availability across turns, with resets at the appropriate points in combat.

## DM combat interface

- [ ] Display an easy-to-read list of characters and their available resources to the right of the initiative order.
- [ ] Allow the DM to assign damage to characters and update their current health.
- [ ] Display player character health publicly while keeping monster health private to the DM.

## Implementation considerations

- [ ] Keep combat state and character resources synchronized across devices through Firebase.
- [ ] Preserve DM-only permissions and concealed combatant names.
- [ ] Ensure the combat interface remains usable on mobile devices.

## Deferred

- Interactive battle maps and turn-based token movement. Continue using manual battle maps for now.
