# Cat Dies! Decide on Funeral

*My magnificent cat curled up in its favourite spot by the window last night. I think..*

*They tell me my cat left to visit one of my distant aunts. Apparently, this aunt has a nice house in..*

Prerequisites
- Has [Pet Cat Modifier](Modifiers#Pet-Cat)

Outcomes
- Remove [Pet Best Friend Modifier](Modifiers#Pet-Best-Friend)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - Remove [Pet Cat Modifier](Modifiers#Pet-Cat)
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - MNM.1213
- (Not: [Dumb Trigger](Triggers#Dumb))
  - -0.6 x Annual Income Gold
  - Remove [Pet Cat Modifier](Modifiers#Pet-Cat)
  - (If: Greedy Trait)
    - Remove Trait: Greedy
  - (Not: Charitable Trait OR Greedy Trait)
    - Add Trait: Charitable
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - MNM.1213
- (If: Lunatic Trait OR Possessed Trait)
  - Remove [Pet Cat Modifier](Modifiers#Pet-Cat)
  - 77803
- (Not: [Dumb Trigger](Triggers#Dumb))