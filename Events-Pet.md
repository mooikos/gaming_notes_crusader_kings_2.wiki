# Bad New Owner

*Today I decided to go and visit my cat at [From.GetTitledFirstName]'s residence. However, when I..*

Outcomes
- Remove Modifier New Owner: [Pet Cat](Modifiers#Pet-Cat) / [Hunting Dog](Modifiers#Pet-Hunting-Dog)
- Add Rival: New Owner
- (If: Friend New Owner)
  - Remove Friend: New Owner
- (If: Lover New Owner)
  - Remove Lover: New Owner

# Cat Dies! Decide on Funeral

*My magnificent cat curled up in its favourite spot by the window last night. I think..*

*They tell me my cat left to visit one of my distant aunts. Apparently, this aunt has a nice house in..*

Prerequisites
- Has [Pet Cat Modifier](Modifiers#Pet-Cat)

Outcomes
- Remove Modifier: [Pet Best Friend](Modifiers#Pet-Best-Friend)
- Remove Modifier: [Pet Cat](Modifiers#Pet-Cat)
- (Not: [Dumb Trigger](Triggers#Dumb))
  - _
- (Not: [Dumb Trigger](Triggers#Dumb))
  - -0.6 x Annual Income Gold
  - (If: Greedy Trait)
    - Remove Trait: Greedy
  - (Not: Charitable Trait OR Greedy Trait)
    - Add Trait: Charitable
- (If: Lunatic Trait OR Possessed Trait)
  - *The guard nods hesitantly and somewhat sullenly walks away. "Don't argue!" I yell..*
  - _
- (If: [Dumb Trigger](Triggers#Dumb))
  - _
- (After)
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - [Pets Death Vision Event](Events-Hermetics#Pets-Death-Vision)

# Dog dies! Decide on funeral

*Your faithful and trusted hunting dog has finally taken his last breath. Long has he..*

Prerequisites
- Has [Hunting Dog Modifier](Modifiers#Pet-Hunting-Dog)

Outcomes
- Remove Modifier: [Hunting Dog Modifier](Modifiers#Pet-Hunting-Dog)
- Remove Event: [Puppy is Growing](#Puppy-is-Growing)
- Remove Event: [Spending Time Outside Training Dog](#Spending-Time-Outside-Training-Dog)
- 
- _ 
  - _
- _ 
  - _
- (If: Lunatic Trait OR Possessed Trait)
  - -2 x Yearly Income Gold
  - Add Modifier Capital: [Pyramid](Modifiers#Pyramid) permanently
- (After)
  - (If: [Distressing Vision Modifier](Modifiers#Distressing-Vision) OR [Pleasing Vision Modifier](Modifiers#Pleasing-Vision))
    - Wait for 35 days + 1-30 days
      - [Pets Death Vision Event](Events-Hermetics#Pets-Death-Vision)   MNM.1213

# Good New Owner

*Today I decided to go and visit my cat at [From.GetTitledFirstName]'s residence. When I arrived I found..*

*Thank you, [From.GetFirstName], for taking such good care of my dog!*

Outcomes
- (If: Friend New Owner)
  - +10 Self Opinion New Owner
- (Not: Friend New Owner)
  - Add Friend: New Owner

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

# Puppy is Growing

*Your dog is growing quickly and is no longer a little puppy. He runs fast and has a..*

Outcomes
- +10 Prestige

# Spending Time Outside Training Dog

*In the past months you have been spending a lot of time outside, training your trusty hunting..*

Outcomes
- (If: [Weak Trigger](Triggers#Weak))
  - Remove Trait: Feeble
  - Remove Trait: Weak
- (Not: [Weak Trigger](Triggers#Weak)) AND (If Trait: Diligent)
  - +1 Health
- (Not: [Weak Trigger](Triggers#Weak)) AND (Not Trait: Diligent)
  - Add Trait: Diligent