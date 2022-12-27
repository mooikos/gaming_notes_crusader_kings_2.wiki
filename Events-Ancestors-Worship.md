# Main Deity

Outcomes
- 20%
  - *You have toiled devoutly in your endeavor to follow the path of..*
  - (If: Diplomacy < 15 AND [Follower of Akka/Dievas/Ayyur](Modifiers))
    - +1 Diplomacy
  - (If: Martial < 15 AND [Follower of Dongo/Perkunas/Perun/TapioAndMielikki](Modifiers))
    - +1 Martial
  - (If: Stewardship < 15 AND [Follower of Bida/Jarilo/Ukko/Zemyna](Modifiers))
    - +1 Stewardship
  - (If: Intrigue < 15 AND [Follower of Anansi/Lempo/Veles/Velnias](Modifiers))
    - +1 Intrigue
  - (If: Learning < 15 AND [Follower of Morana/Tsumburbara](Modifiers))
    - +1 Learning
- 15% (Not Courtier/Vassal: Friend, [Inaccessible Trigger](Triggers#Inaccessible) Incapable, Lover, Prisoner, Rival) AND Same [Follower of XYZ](Modifiers) AND (Not: [Follower of Anansi/Dan](Modifiers))
  - *It is early morning and you are at the shrine dedicated to..*
  - *It is a fine day and you are out hunting with a small party. As you..*
  - *Many find it odd that a [Root.GetTitle] [], but tending..*
  - *When you needed an accomplice in a small scheme, [From.GetTitledFirstName] proved to..*
  - _
    - Add Friend: Courtier/Vassal
  - _
    - +50 Piety
- 15%
  - (If: [Follower of Dongo/Perkunas/Perun/Ukko](Modifiers)
    - (Not Trait of Any Heir > Child > Ward > Lover > Spouse: Brave/Willful AND Not Already Scared of Thunders)
      - *You sit huddled up together by the fire, the air thick with tension. The skies..*
      - Above Target: +50 Piety
      - 25%
        - (Not Trait: Brave)
          - [Add Brave Effect](Effects#Add-Brave)
        - (If Trait: Brave)
          - +100 Prestige
        - Add Trait Above Target: Wilful
      - 15%
        - Add Modifier: [Struck by Lightning](Modifiers#Struck-by-Lightning)
      - 60% Nothing
  - (If: [Follower of Jarilo/Lempo](Modifiers) AND Any Courtier/Vassal: (If: [Attraction Trigger](Triggers#Attraction)) AND (Not: [is_close_relative](https://ck2.paradoxwikis.com/Conditions) AND Prisoner))
    - (If Courtier/Vassal: [Fair Trigger](Triggers#Fair) OR [Follower of Jarilo/Lempo](Modifiers))
      - *You are dancing at the fertility rite held in Jarilo's honor as your eyes find [From.GetTitledFirstName]'s across..*
      - *You are dancing at the secret rite held in Lempo's honor as your eyes find [From.GetTitledFirstName]'s across..*
      - _
        - [Add Lustful Effect](Effects#Add-Lustful)
        - +50 Piety
        - [Unprotected Sex Effect](Effects#Unprotected-Sex)
      - (Not: Lover)
        - Add: Lover
        - (If Trait: Homosexual)
          - Add Other Trait: Homosexual
        - [Unprotected Sex Effect](Effects#Unprotected-Sex)
      - _
        - _
    - (Not: Above)
      - Random Courtier/Vassal: Same as Above
  - (If: [Follower of Akka/Tsumburbara/Zemyna](Modifiers) AND ((If: Male OR (Female AND Age < 46)) AND (Not Trait: Celibate/Eunuch))
    - (If Random Spouse: Same as above)
      - *Lately, you have striven to act in the spirit of [Akka/Tsumburbura/Zemyna] by treating your [From.GetHusbandWife] ..*
      - _
        - (Not: Lover OR Rival)
          - Add: Lover
        - (If: Rival)
          - Remove: Rival
        - (If: [Follower of Akka/Tsumburbara/Zemyna](Modifiers))
          - Add Modifier: [Akka/Tsumburbara/Zemyna's Blessing](Modifiers)) for 5 years
        - (If: Liege of Own Child)
          - Add Modifier to Child: [Happy Parent](Modifiers#Happy-Parent) for 5 years
        - [Unprotected Sex Effect](Effects#Unprotected-Sex)
      - 50%
        - Add Trait: Chaste
  - (If: [Follower of Morana/Veles/Velnias](Modifiers)
    - (If: (Heir > Child > Ward > Courtier AND Age > 3) AND Not Asked About Death for it) 
      - (Not: Heard a Story Recently)
        - *Your [GetFromRelation], little [From.GetFirstName], has sought you out with a dead bird..*
        - _
          - Chance: 25%
            - Add Trait: Kind
          - Chance: 50%
            - Remove Trait: Cruel
          - 60%
            - (Not Trait: Idolizer)
              - Add Trait Target: Idolizer
            - Target: +1 Learning
            - Heard an Inspiring Story Recently
          - 40%
            - (Not Trait: Idolizer)
              - Add Trait Target: Indolent
            - Target: -1 Learning
            - Heard an Dull Story Recently
          - Wait for 3 days
            - Below Heard a Story Recently
        - _
          - Chance: 25%
            - Add Trait: Cruel
          - Chance: 50%
            - Remove Trait: Kind
          - 60%
            - (Not Trait: Willful)
              - Add Trait Target: Willful
            - Target: +1 Intrigue
            - Heard an Hardening Story Recently
          - 40%
            - (Not Trait: Rowdy OR Timid)
              - Add Trait Target: Timid
            - Target: -1 Intrigue
            - Heard an Inspiring Story Recently
          - Wait for 3 days
            - Below Scary a Story Recently
        - _
          - _
      - (If: Heard a Story Recently)   TOG.7515
        - *Your tale seemed to calm [From.GetTitledFirstName]. As you spoke, [From.GetSheHe] listened intently, while..*
        - *[From.GetTitledFirstName] listened to your tale for a while. Once it had calmed [From.GetHerHim], [From.GetSheHe] seemed to..
        - *Little [From.GetFirstName] listened in silence, a serious look on [From.GetHerHis] face. You could tell..*
        - *Little [From.GetFirstName] listened in silence, a terrified look on [From.GetHerHis] face. Towards the end..*
        - Same as Above
        - Remove Heard a Story Recently
  - (If: [Follower of TapioAndMielikki](Modifiers)
    -   TOG.7517
- 20%
  - (If: [Follower of Dongo/Perkunas/Perun/TapioAndMielikki](Modifiers)
    -   TOG.7516
  - (If: [Follower of Akka/Ayyur/Dievas](Modifiers)
    -   TOG.7518
  - (If: [Follower of Bida/Jarilo/Ukko/Zemyna](Modifiers)
    -   TOG.7520
  - (If: [Follower of Lempo/Veles/Velnias](Modifiers)
    -   TOG.7522
  - (If: [Follower of Morana/Tsumburbara](Modifiers)
    -   TOG.7524
- 50%
  - (If: No Monument Already)
    - TOG.7525
- 30%
  - Nothing
- Wait for 1000 days + 1-400 days
  - TOG.7100

# Pick Patron Deity West African

*There are many deities whom I can choose to follow. Will it be motherly Tsumburbura, Goddess of Fertility? Perhaps..*

Outcomes
- (If Courtier: Age > 15 AND Same Religion (Not: Prisoner) AND (Not: [Minor Deity Trigger](Triggers#Minor-Deity)))
  - Wait for 1 days
    - [Pick Patron Deity Decision Event](#Pick-Patron-Deity-Decision)
- Either (in hidden menus) + Follow Up Text
  - Add Modifier: [Follower of Anansi](Modifiers#Follower-of-Anansi)
  - Add Modifier: [Follower of Ayyur](Modifiers#Follower-of-Ayyur)
  - Add Modifier: [Follower of Bida](Modifiers#Follower-of-Bida)
  - Add Modifier: [Follower of Dan](Modifiers#Follower-of-Dan)
  - Add Modifier: [Follower of Dongo](Modifiers#Follower-of-Dongo)
  - Add Modifier: [Follower of Tsumburbura](Modifiers#Follower-of-Tsumburbura)

# Worship the Ancestors

Prerequisites
- Pagan Religion: Baltic, Finnish, Slavic, Tengri, West African

Outcomes
- (If: Health < 4 OR [Disease](https://ck2.paradoxwikis.com/Traits#Diseases) OR [Symptoms](https://ck2.paradoxwikis.com/Traits#Symptoms)) Health
- (Not: Cruel Trait) Relationships
- (Not: Craven Trait) War
- (Not: Nomadic) Prosperity
- (Not: [Dumb Trigger](Triggers#Dumb)) Wisdom

- Wait for 3 days

*(Part 2) You asked your Ancestors for [??]. Now it is time to present your offering - what will..*

Outcomes
- (Not Trait: ((Blinded OR One-Eyed) AND One-Handed AND One-Legged) OR Maimed)
  - +100 Piety
  - One from Order: One-Eyed, One-Handed, One-Legged
  - Severely Injured
- (If: (Have Prisoner AND Prisoner Age >= 12) OR ([Unimportant Trigger](Triggers#Unimportant) Courtier AND Courtier Age >= 12))
  - +60 Piety
  - Prison or Courtier dies
- _
  - -1 x Yearly Income Gold
  - +40 Piety
- _
  - -5 Gold
  - +10 Piety
- Wait for 3 days

*(Part 3) You lay down on the offering stone, bracing yourself for the ritual..*

*The offering struggled violently when the [Root.Religion.GetPriestTitle] and her disciples..*

*Together with the [Root.Religion.GetPriestTitle] and her disciples you placed a great bounty..*

*You placed the delicate little idol on the offering stone and paid your respect to your..*

## Health
- (Limb / Human / Big / Small "Weights")
  - 10% / 5%  / 1%  / 1%  : Wait for 30 days
    - (If: [Disease Trigger](Triggers#Disease))
      - *I am sick, I know I am. Yet my physician has been struck dumb by how much..*
      - Remove all [Diseases](https://ck2.paradoxwikis.com/Traits#Diseases)
    - (Not: [Disease Trigger](Triggers#Disease))
      - *It is impossible to prove, but I do think I feel slightly better than usual..*
      - Add Permanent Modifier: [Blessing of Health](Modifiers#Blessing-of-Health)
  - 15% / 10% / 1%  / 1%  : Wait for 300 days (Not: [Strong Trigger](Triggers#Strong))
    - *I am not sure that athleticism runs in my family, but it never hurts to try a little. However..*
    - Add Trait: Robust
    - Remove Trait: Weak
    - Remove Trait: Feeble
  - 30% / 30% / 50% / 30% : Wait for 200 days
    - *I guess it could be the nettle soup I've started eating lately, or the recent good weather..*
    - Add Modifier: [Invigorated](Modifiers#Invigorated) for 10 years
  - 5%  / 5%  / 10% / 30% : Wait for 150 days
    - *Ever since I begged the Ancestors to aid me with my failing health, I have been feeling..*
    - Wait for 20 days
      - [Meta Ill Event](Events-Health#Meta-Ill) 
  - 35% / 30% / 50% / 40% : Nothing

## Relationships 
- (Limb / Human / Big / Small "Weights")
  - 10% / 10% / 1%  / 1%  : Wait for 350 days
    - *Recently I have felt as if I have gained a totally new understanding of my people. What drives..*
    - Add [Respected by the People Modifier](Modifiers#Respected-by-the-People) permanent
  - 15% / 15% / 15% / 5%  : Wait for 100 days
    - *I don't know why I have never noticed [ancestors_lover.GetTitledFirstName] before. In fact, I have..*
    - Find or [Create Lover](Characters-Generation#Lover) Courtier
      - [is_adult](https://ck2.paradoxwikis.com/Conditions) Man/Women based on [Prefers Men Trigger](Triggers#Prefers-Men)
      - Not: Incapable Trait, [is_close_relative](https://ck2.paradoxwikis.com/Conditions), [is_lover](https://ck2.paradoxwikis.com/Conditions), Prisoner
    - Add Lover
    - Lover Add Trait: Homosexual
    - (If: Lover is Woman) 50% Pregnancy
  - 15% / 15% / 15% / 5%  : Wait for 150 days
    - *There are few things I enjoy more than the company of [ancestors_friend.GetTitledFirstName]. I know..*
    - Find or [Create Friend](Characters-Generation#Friend) Courtier
      - Not: [Inaccessible Trigger](Triggers#Inaccessible), Incapable Trait, [is_friend](https://ck2.paradoxwikis.com/Conditions), [is_lover](https://ck2.paradoxwikis.com/Conditions), [is_rival](https://ck2.paradoxwikis.com/Conditions), Prisoner
    - Add Friend
    - Do Not Add Friend
  - 10% / 10% / 20% / 10% : Wait for 300 days
    - *I've been thinking a lot about my Ancestors lately and I'm reminded by the elusive nature of friendships..*
    - Add [Good Listener Modifier](Modifiers#Good-Listener) for 10 years
  - 10% / 10% / 15% / 20% : Wait for 100 days
    - *Recently this gorgeous black and white cat has been following me around everywhere. It seems..*
    - (Not: [Pet Cat Modifier](Modifiers#Pet-Cat)
      - Add [Pet Cat Modifier](Modifiers#Pet-Cat) permanent
      - Wait for 3000 days + 1-2000 days
        - [Cat Dies! Decide on Funeral Event](Events-Pet#Cat-Dies-Decide-on-Funeral)
      - Wait for 30 + 1-100 days
        - *Your two pets truly fight like cat and dog. You can barely sleep at night unless you lock..*
        - Random Friend/Courtier: Age > 7 AND Not Trait Cruel AND Not Trait Incapable AND Not Modifier Pet Cat/Hunting Dog
        - Wait for 30 days + 1-30 days
          - *Today, when you were going for a hunt, you couldn't find your loyal canine companion..*
          - *It is time to go to bed and you are searching for your cat. You attempt your..*
          - *Some time was just what your pets needed. One day they simply stopped fighting and..*
          - 25%
            - Remove Modifier: [Pet Hunting Dog](Modifiers#Pet-Hunting-Dog)
            - _
              - 75%
                - Add Trait: Depressed
            - _
              - Remove Modifier: [Pet Cat](Modifiers#Pet-Cat)
          - 25%
            - Remove Modifier: [Pet Cat](Modifiers#Pet-Cat)
            - _
              - 75%
                - Add Trait: Depressed
            - _
              - Remove Modifier: [Pet Hunting Dog](Modifiers#Pet-Hunting-Dog)
          - 50%
            - Add Modifier: [Pet Best Friends](Modifiers#Pet-Best-Friends)
        - _
          - Remove Modifier: [Pet Hunting Dog](Modifiers#Pet-Hunting-Dog)
          - Add Modifier Friend/Courtier: [Pet Hunting Dog](Modifiers#Pet-Hunting-Dog)
          - Wait for 100 days
            - (If Trait Friend/Courtier: Affectionate, Celibate, Charitable, Gregarious, Kind, Patient, Playful, Schemer)
              - [Good New Owner Event](Events-Pet#Good-New-Owner)
            - (If Trait Friend/Courtier: Brooding, Cruel, Haughty, Impaler, Wroth)
              - [Bad New Owner Event](Events-Pet#Bad-New-Owner)
          - Wait for 2555 days + 1-1000 days
            - [Dog Dies! Decide on Funeral Event](Events-Pet#Dog-Dies-Decide-on-Funeral)
        - _
          - Remove Modifier: [Pet Cat](Modifiers#Pet-Cat)
          - Add Modifier Friend/Courtier: [Pet Cat](Modifiers#Pet-Cat)
          - Wait for 100 days
            - (If Trait Friend/Courtier: Affectionate, Celibate, Charitable, Gregarious, Kind, Patient, Playful, Schemer)
              - [Good New Owner Event](Events-Pet#Good-New-Owner)
            - (If Trait Friend/Courtier: Brooding, Cruel, Haughty, Impaler, Wroth)
              - [Bad New Owner Event](Events-Pet#Bad-New-Owner)
          - Wait for 2555 days + 1-1000 days
            - [Cat Dies! Decide on Funeral Event](Events-Pet#Cat-Dies-Decide-on-Funeral)
    - _
      - Add [Bad Person Modifier](Modifiers#Bad-Person) for 1 year
  - 5%  / 5%  / 10% / 20% : Wait for 150 days
    - *Did [ancestors_rival.GetTitledFirstName] always bug me like this? Not only does [ancestors_rival.GetSheHe] constantly..*
    - Find or [Create Rival](Characters-Generation#Rival) Courtier
      - Not: [Inaccessible Trigger](Triggers#Inaccessible), Incapable Trait, [is_friend](https://ck2.paradoxwikis.com/Conditions), [is_lover](https://ck2.paradoxwikis.com/Conditions), [is_rival](https://ck2.paradoxwikis.com/Conditions), Prisoner
    - Add Rival
  - 35% / 35% / 35% / 35% : Nothing

## War
- (Limb / Human / Big / Small "Weights")
  - 15% / 10% / 5%  / 1%  : Wait for 150 days
    - *It seems as if people from far and wide have heard of my offering to the Ancestors. Now..*
    - Add Modifier in Capital: [Inspired Warriors](Modifiers#Inspired-Warriors)
  - 25% / 20% / 10% / 5%  : Wait for 100 days
    - *My [Root.GetMarshalName] [ancestors_marshal.GetFirstName] has suggested some interesting changes concerning how..*
    - *One of my commanders has suggested some interesting changes concerning how we train and equip our..*
    - +100 Military Technology
  - 25% / 20% / 10% / 5%  : Wait for 100 days
    - *I have recently noticed one of my soldiers. [ancestors_commander.GetFirstName] is something else..*
    - (If: [Notable Status of Women](https://ck2.paradoxwikis.com/Realm_laws#Status_of_Women) OR [Full Status of Women](https://ck2.paradoxwikis.com/Realm_laws#Status_of_Women) OR [Game Rule: Gender `all`](Game-Rules#Gender)) OR [Matriarchal Religion Doctrine](Religions#Matriarchal)
      - Create Female [Commander](Characters-Generation#Commander-Ancestors)
    - (Not: Above)
      - Create Male [Commander](Characters-Generation#Commander-Ancestors)
  - 15% / 10% / 5%  / 5%  : Wait for 360 days (Not: [Strong Trigger](Triggers#Strong))
    - *I am not sure that athleticism runs in my family, but it never hurts to try a little. However..*
    - Add Trait: Robust
    - Remove Trait: Weak
    - Remove Trait: Feeble
  - 10% / 10% / 20% / 15% : Wait for 360 days (If: [can_have_more_leadership_traits](https://ck2.paradoxwikis.com/Conditions))
    - *If my Ancestors ever taught me anything, it is that a warrior's greatness..*
    - One of Traits (10% each): Cavalry Leader, Defender, Flanker, Heavy Infantry Leader, Inspiring Leader, Light Foot Leader, Siege Leader
  - 5%  / 5%  / 10% / 15% : Wait for 100 days
    - *Oh, [Root.Religion.GetRandomEvilGodName] be cursed! Today I made a senseless mistake in the..*
    - [Add Maimed Effect](Effects#Add-Maimed)
  - 35% / 35% / 35% / 35% : Nothing

## Prosperity
- (Limb / Human / Big / Small "Weights")
  - 1%  / 5%  / 5%  / 1%  : Wait for 500 days
    - (If: Capital [Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
      - *The recent epidemics have ravaged my capital [Root.Capital.GetName] and its populace. However, during..*
      - [Decrease Depopulation Effect](Effects#Decrease-Depopulation)
    - (Not: Capital [Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
      - *The last few seasons have been treating my capital [Root.Capital.GetName] well, and by well..*
      - (Not: [Booming Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
        - [Increase Prosperity Effect](Effects#Increase-Prosperity)
      - (If: [Booming Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
        - +1 x Yearly Income (Min 50) Gold
  - 15% / 15% / 15% / 5%  : Wait for 100 days
    - *My [Root.GetTreasurerName] [ancestors_treasurer.GetFirstName] has come to me with some new ideas regarding trade..*
    - *One of my advisors has come to me with some new ideas regarding trade and infrastructure. All of them seem..*
    - +100 Economy Technology
  - 10% / 15% / 15% / 10% : Wait for 100 days
    - *Recently I have had good fortune and made quite a few bargains. At first, it was only..*
    - Add Modifier: [Bargainer](Modifiers#Bargainer) for 10 years
  - 5%  / 5%  / 10% / 10% : Wait for 300 days
    - *One of my subjects realized that I have been overtaxing everyone for quite some time, and now..*
    - Add Modifier: [Overtaxed Subjects](Modifiers#Overtaxed-Subjects) for 5 years
  - 20% / 35% / 35% / 20% : Nothing

## Wisdom
- (Limb / Human / Big / Small "Weights")
  - 10% / 5%  / 1%  / 1%  : Wait for 400 days (Not: [Smart Trigger](Triggers#Smart))
    - *I have been contemplating the tales of my Ancestors. I am more than a little impressed by..*
    - Add Trait: Shrewd
    - Remove Trait: Dull
    - Remove Trait: Imbecile
    - Remove Trait: Slow
  - 15% / 15% / 15% / 5%  : Wait for 200 days
    - *An intriguing woman by the name of [ancestors_wise_woman.GetFirstName] recently joined my court. I could tell..*
    - Create [Wise](Characters-Generation#Wise-Ancestors)
    - Add Modifier to Wise: [Loyal/Trusted Servant](Modifiers#LoyalTrusted-Servant)
  - 15% / 15% / 15% / 5%  : Wait for 300 days
    - *I enter my study only to find a stunning owl perched on my window sill. It observes me with..*
    - Add Modifier: [Pet Owl](Modifiers#Pet-Owl) permanently
    - Wait for 3500 days + 1-2000 days
      - [Owl Dies! Decide on Funeral Event](Events-Pet#Owl-Dies-Decide-on-Funeral)
  - 5%  / 10% / 20% / 10% : Wait for 300 days
    - *I know that my Ancestors always valued a wise and sharp mind, so I have decided..*
    - Add Modifier: [New Insights](Modifiers#New-Insights) for 10 years
  - 3%  / 5%  / 10% / 10% : Wait for 200 days (Not: [Dumb Trigger](Triggers#Dumb))
    - *During the last few weeks, I have been studying the tales of my Ancestors with the aid..*
    - (If Trait: Shrewd)
      - Remove Trait: Shrewd
    - (Not Trait: Shrewd)
      - Add Trait: Dull
  - 20% / 35% / 35% / 20% : Nothing


