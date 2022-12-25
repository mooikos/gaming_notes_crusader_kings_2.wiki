# Cat Dies! Decide on Funeral

*My magnificent cat curled up in its favourite spot by the window last night. I think..*

*They tell me my cat left to visit one of my distant aunts. Apparently, this aunt has a nice house in..*

Prerequisites
- Has [Pet Cat Modifier](Modifiers#Pet-Cat)

Outcomes
- Remove [Pet Best Friend Modifier](Modifiers#Pet-Best-Friend)
- Remove [Pet Cat Modifier](Modifiers#Pet-Cat)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - [Pets Death Vision Event](Events-Hermetics#Pets-Death-Vision)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - -0.6 x Annual Income Gold
  - (If: Greedy Trait)
    - Remove Trait: Greedy
  - (Not: Charitable Trait OR Greedy Trait)
    - Add Trait: Charitable
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - [Pets Death Vision Event](Events-Hermetics#Pets-Death-Vision)
- (If: Lunatic Trait OR Possessed Trait)
  - *The guard nods hesitantly and somewhat sullenly walks away. "Don't argue!" I yell..*
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - [Pets Death Vision Event](Events-Hermetics#Pets-Death-Vision)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - _