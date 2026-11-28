---
name: wow-game-data
description: Look up a spell ID, a talent, a spell effect value or an item on WoW Forever before code uses the number. Not for API names, events or CVars (use `wow-api-verify`).
---

# Look up WoW Forever game data

Do not write a spell ID, a talent or an effect value from memory. Forever content differs from Classic, TBC and Wrath. A number from another client or another addon has no source until you check it.

1. Open the Wowhead Forever page of the spell: `https://www.wowhead.com/forever/spell=ID`. Use the `/forever/` path. The `/classic/` and `/tbc/` pages show other data.
2. Read the name and the effect rows. An effect row shows a type and a value, for example `Allow % of Mana Regeneration to Continue in Combat`, value 50%. The description text can be missing, so the effect rows are the source.
3. If the page gives a 404, the spell does not exist on Forever. Do not use the ID.
4. A talent has one spell ID for all its ranks, and the page lists the value of each rank. Read the rank of the character from the trait node (`activeRank`), not from one ID for each rank.
5. Write the ID, the value and the source in a comment next to the data.
6. Add a check in `tests/ingame` that the ID names the expected spell (`C_Spell.GetSpellName`) and that the character knows it (`C_SpellBook.IsSpellKnown`). The user types `/reload` (`wow-test-client` skill).

Facts rank in this order: a runtime probe of the client, Wowhead Forever, other fan sites. If a value is not certain, name its source in the code and in the document.
