# List

## Meta Ill

**

Prerequisites
- Health > 3.0
- Not: [Ill Trigger](Triggers#Ill)

Chance
- Health > 6 => 66%
- Health > 7 => 50%
- Health > 8 => 50%
- Trait: Depressed => 200%
- Trait: Stressed => 200%
- Trait: Strong => 66%
- Trigger: [Weak](Triggers#Weak) => 200%
- Location: Oubliette => 133%
- Location: Dungeon => 110%
- Game Rule: [Non Epidemic Diseases](Game-Rules#Non-Epidemic-Diseases)
  - `more` => 200%
  - `fewer` => 50%
  - `rare` => 25%
  - `none` => Disabled

Outcomes
- add_symptom_effect (will do it when needed)
