# Martial

## [Focus: War](https://ck2.paradoxwikis.com/Focus#Focuses)

### (Regular Triggers)

Prerequisites
- Age > 15
- Not: Busy with Other Things, [in_command](https://ck2.paradoxwikis.com/Conditions), Incapable, Prisoner
- Not Trait: Infirm

Chance
- 1 ~ every 3 years

Outcomes
- 30% (Not: Recent Run Training)
  - [WoL.11101]
- 30% (Not Trait: Slothful) AND (If Trait Courtier: Slothful)
  - [WoL.11102]
- 30% (Not: Recent Spear Throwing)
  - [WoL.11103]
- 30% (Not Friend: Sparring Partner)
  - [Sparring Partner](#Sparring-Partner)
- 30% (If: Sparring Partner) AND (If Friend: Sparring Partner)
  - [WoL.11113]
- 30% (If: Sparring Partner) AND (If Friend: Sparring Partner)
  - [WoL.11114]
- 30% (Not Recent Wargame)
  - [WoL.11115]

### Alexander/Ashoka the Great

*History is a subject that has always fascinated you, and you have spent the last few weeks..*

Prerequisites
- Ruler, Min Age 16
- Not: Incapable, Prisoner
- Not: Lifestyle Trait OR Martial >= 8
- Not Already: [Student of Strategy](Modifiers#Student-Of-Strategy), [Adept of Strategy](Modifiers#Adept-Of-Strategy), Strategist
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

Outcomes
- _
  - +1 Martial
- _
  - Add Modifier: [Student of Strategy](Modifiers#Student-Of-Strategy) permanent
  - Wait for 301-1200 days

*(Part 2) After many months studying the campaigns of Alexander the Great you have acquired many..*

Outcomes
- (If [Student of Strategy](Modifiers#Student-Of-Strategy))
  - Remove Modifier: [Student of Strategy](Modifiers#Student-Of-Strategy)
  - Add Modifier: [Adept of Strategy](Modifiers#Adept-Of-Strategy) permanent
- (If No Lifestyle Trait) (Needs [Adept of Strategy](Modifiers#Adept-Of-Strategy))
  - Add Trait: Strategist
- (If [Adept of Strategy](Modifiers#Adept-Of-Strategy))
  - +25 Prestige
- (If Strategist)
  - Add Modifier: [Innovations Strategic](Modifiers#Innovations-Strategic) for 1095 days

### Drunken Warrior

*It is rumored that a great warrior from the distant east is currently passing through..*

Prerequisites
- Ruler, Min Age 16, Martial < 8
- Not: Hiding, Incapable, Prisoner, [Inaccessible Trigger](Triggers#Inaccessible)
- Not Completed: [Drunken Warrior](#Drunken-Warrior)
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

*(Part 2) After a long search you find the fabled warrior you had been looking for at a local inn. Reeking..*

*As the old man struggles to recover from his hangover, you explain, in a quiet voice, your quest to..*

Outcomes
- _
  - -50 Gold
  - Wait for 51-60 days
- Retry

*(Part 3) The old warrior from the east has settled down in your castle, and your training is proceeding well..*

Outcomes
- +1 Martial
- Wait for 51-60 days

*(Part 4) You take a boat trip with your old warrior teacher on a nearby lake. As he fishes..*

Outcomes
- (Needs Wroth)
  - -15 Prestige
- _
  - +1 Martial
  - Wait for 51-60 days

*(Part 5) As dusk falls after an intense day of sparring, you watch the setting sun from the castle ramparts..*

Outcomes
- +15 Prestige
- +2 Martial
- Remove Traits: Frail, Weak

### Horsemanship

*You have been studying the art of mounted combat under the tutelage of a skilled local..*

Prerequisites
- Ruler, Min Age 16, Martial < 8
- Not: Incapable, Prisoner
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

Outcomes
- +1 Martial

### Sparring Partner

*Your daily routine involves repeatedly swinging your blade at a training dummy, however, you can..*

Outcomes
- (If Realm Character: Age > 15, Age < 50 Male) AND (Not Realm Character: [is_friend, is_rival](https://ck2.paradoxwikis.com/Conditions) AND (Not Trait Realm Character: Incapable, Infirm)
  - Self and Target become Sparring Partner
  - Add Friend: Target
- _
 - _

### Street Ruffians

*As you make your way home late one night escorted by your bodyguard, you run..*

Prerequisites
- Ruler, Min Age 16, Martial < 8
- Not: Hiding, Incapable, Prisoner, [Inaccessible Trigger](Triggers#Inaccessible)
- Not Completed: [Street Ruffians](#Street-Ruffians)
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

Outcomes
- _
  - (If Pacifist) -20 Piety
  - 50% Part 2 (Success)
    - +2 Martial
    - +15 Prestige
  - 50% Part 3 (Failure)
    - (Needs Cruel)
      - +1 Martial
      - -10 Piety
    - _
      - +1 Martial
      - -15 Prestige
- Finish

### Toy Army

*The art of leading men into battle has always fascinated you. To study this critical..*

Prerequisites
- Ruler, Man, Martial < 8
- Not: Hiding, Incapable, Prisoner, Unmarried, [Inaccessible Trigger](Triggers#Inaccessible)
- Not Completed: [Toy Army](#Toy-Army)
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

Outcomes
- +1 Martial

*(Part 2) You have learned of other enthusiasts in [Root.Location.GetName] who share your interest..*

*You make your way to the small hovel where the gaming enthusiasts have gathered. Your bodyguards kick..*

Prerequisites
- Min Age 16

Outcomes
- Wait for 10 days
  - 50% Part 3 (Success)
  - 50% Part 4 (Failure)
- Finish

*(Part 3) As your armored guards stand at silent attention along the walls of the hut, you do battle..*

Outcomes
- +2 Martial
- +15 Prestige
- Repeat Part 2

*(Part 4) As your armored guards stand at silent attention along the walls of the hut, you do battle..*

Outcomes
- (Needs Wroth)
  - +1 Martial
  - -10 Piety
  - Repeat Part 2
- _
  - +1 Martial
  - -15 Prestige
  - Repeat Part 2

### Training with the Guard

*You have decided to join your personal guard in their daily training regimen at dawn. Things were..*

Prerequisites
- Ruler, Min Age 16, Martial < 8
- Not: Incapable, Prisoner
- Not in Progress: [Drunken Warrior](#Drunken-Warrior), [Toy Army](#Toy-Army)

Outcomes
- +1 Martial

# Stewardship

## [Focus: Business](https://ck2.paradoxwikis.com/Focus#Focuses)

### Book Keeping

??

### Delegation

??

### Land Survey

??

### Servant Staff

??

### The Garden

??

### The Inn

??