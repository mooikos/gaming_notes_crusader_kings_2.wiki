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
- (If: [Dumb Trigger](Triggers#Dumb))
  - _

# Owl Dies! Decide on Funeral

*My magnificent pet owl has finally taken her last breath. Although I have been her guardian..*

*My owl won't wake up. They tell me she has moved on to the next world, but why would she not..*

Outcomes
- Remove [Pet Owl Modifier](Modifiers#Pet-Owl)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - _
  - _
- (If: Lunatic Trait OR Possessed Trait)
  - 80%: Nothing
    - *A servant gasps as I throw myself from the balcony. Wind in my hair, I soar through the..*
  - 20%
    - *A servant gasps as I step off from the balcony. He does not know I can fly! The air caresses..*
    - Death!!
- (If: [Dumb Trigger](Triggers#Dumb))
  - _