# Add Brave
- (Not Trait: Brave/Craven)
  - *There is nothing to fear, but fear itself. I've gained the Brave! trait.*
  - Add Trait: Brave
  - Remove Trait: Craven

# Add Kinslayer
- (If: [is_ancestor_of, is_descendant_of, sibling](https://ck2.paradoxwikis.com/Conditions)) AND (Not: [Islam](https://ck2.paradoxwikis.com/Religion#Religion_groups) OR [is_tribal](https://ck2.paradoxwikis.com/Conditions)))
  - Add Trait: Kinslayer
- (If: [is_aunt_uncle_of, is_cousin_of, is_nibling_of](https://ck2.paradoxwikis.com/Conditions)) AND (Not: [Islam](https://ck2.paradoxwikis.com/Religion#Religion_groups) OR [is_tribal](https://ck2.paradoxwikis.com/Conditions)))
  - Add Trait: Familial Kinslayer
- (If: [dynasty](https://ck2.paradoxwikis.com/Conditions) Same as Target) AND (Not: [Islam](https://ck2.paradoxwikis.com/Religion#Religion_groups) OR [is_tribal](https://ck2.paradoxwikis.com/Conditions)))
  - Add Trait: Dynastic Kinslayer
- (If: Above AND [is_tribal](https://ck2.paradoxwikis.com/Conditions))
  - Add Trait: Tribal Kinslayer

# Add Lustful
- (Not Trait: Caste/Lustful)
  - *Life spent in the arms of another, is a life spent well. I've gained the Lustful! trait.*
  - Add Trait: Lustful
  - Remove Trait: Caste

# Add Maimed
- (Not Trait: Disfigured) 10%
  - *Your formerly smooth face is now a torn, disgusting mess. You are Disfigured.*
  - Add Trait: Disfigured
- (Not Trait: Mangled) 5%
  - *The shape of your body has changed forever, crushed bones and damage to your internal..*
  - Add Trait: Mangled
- (Not Trait: One-Eyed) 15%
  - *Briefly, you could see it coming. Perhaps you could have acted differently to avoid this. You are..*
  - Add Trait: One-Eyed
- (Not Trait: One-Handed) 20%
  - *There is only a stump where your hand used to be, you are now One-Handed*
  - Add Trait: One-Handed
- (Not Trait: One-Legged) 10%
  - *Excruciating pain is shooting through your whole body, originating from the stump where your leg used to..*
  - Add Trait: One-Legged

# Calculate Weather Status
- (If: Mostly Drought >= Drought Risk >= Light Rain >= Heavy Rain)
  - Mostly Drought / Drought Risk / Light Rain / Heavy Rain
- (If: Any Rain > Any Drought)
  - One Rain is Higher than One Drought
- (If: Light Rain > Drought)
  - Light Rain is Higher than Drought
- (If: Light Rain > Drought Risk)
  - Light Rain is Higher than Drought Risk
- (If: Heavy Rain > Drought)
  - Heavy Rain is Higher than Drought
- (If: Heavy Rain > Drought Risk)
  - Heavy Rain is Higher than Drought Risk


# Change Rain
- [Remove Rain Modifier Effect](#Remove-Rain-Modifier)
- (If Modifier Province: [Africa Heavy Rain](Modifiers#Africa-Heavy-Rain))
  - 10% x2 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (If: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather)
    - (If Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
      - Remove Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
    - Add Modifier Province: [Africa Drought Risk](Modifiers#Africa-Drought-Risk) permanently
  - 10% x2 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (Not: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather)
    - Add Modifier Province: [Africa Light Rain](Modifiers#Africa-Light-Rain) permanently
  - 10% _
- (If Modifier Province: [Africa Light Rain](Modifiers#Africa-Light-Rain))
  - 10% x2 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (If: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather) x2 (If: Had [Africa Light Rain](Modifiers#Africa-Light-Rain) > 3600 days) x2 (If: Had [Africa Light Rain](Modifiers#Africa-Light-Rain) > 6000 days)
    - (If Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
      - Remove Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
    - Add Modifier Province: [Africa Drought Risk](Modifiers#Africa-Drought-Risk) permanently
  - 10% x3 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (Not: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather)
    - Add Modifier Province: [Africa Heavy Rain](Modifiers#Africa-Heavy-Rain) permanently
  - 10% _
- (If Modifier Province: [Africa Drought Risk](Modifiers#Africa-Drought-Risk))
  - 10% x2 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (Not: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain)
    - (If Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
      - Remove Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
    - Add Modifier Province: [Africa Drought Risk](Modifiers#Africa-Drought-Risk) permanently
  - 10% x3 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (Not: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather)
    - Add Modifier Province: [Africa Light Rain](Modifiers#Africa-Light-Rain) permanently
  - 10% _
- (If Modifier Province: [Africa Drought](Modifiers#Africa-Drought))
  - 10% x3 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (Not: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather) x2 (If: Had [Africa Light Rain](Modifiers#Africa-Light-Rain) > 3600 days) x2 (If: Had [Africa Light Rain](Modifiers#Africa-Light-Rain) > 6000 days)
    - Add Modifier Province: [Africa Heavy Rain](Modifiers#Africa-Heavy-Rain) permanently
  - 15% x3 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (If: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (Not: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather) x2 (If: Had [Africa Drought](Modifiers#Africa-Drought) > 3600 days) x2 (If: Had [Africa Drought](Modifiers#Africa-Drought) > 6000 days)
    - (If Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
      - Remove Modifier: [Africa Successful Rituals](Modifiers#Africa-Successful-Rituals)
    - Add Modifier Province: [Africa Drought Risk](Modifiers#Africa-Drought-Risk) permanently
  - 10% x2 (Not: [Any Neighbour Province Has Light Rain Effect](Triggers#Any-Neighbour-Province-Has-Light-Rain) x2 (Not: [Any Neighbour Province Has Heavy Rain Effect](Triggers#Any-Neighbour-Province-Has-Heavy-Rain) x2 (If: [Any Neighbour Province Has Dry Weather Effect](Triggers#Any-Neighbour-Province-Has-Dry-Weather)
    - _
- Weather will not change again for 300 days

# Decrease Depopulation
- (If Modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - Remove Modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
- (If Modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - Remove Modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
  - Add Modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation) permanently
- (If Modifier: [Severe Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - Remove Modifier: [Severe Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
  - Add Modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation) permanently

# Decrease Prosperity
- (If Modifier: [Booming Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
  - Remove Modifier: [Booming Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity)
  - Add Modifier: [Flourishing Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity) permanently
  - Set Prosperity: 250
- (If Modifier: [Flourishing Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
  - Remove Modifier: [Flourishing Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity)
  - Add Modifier: [Prospering Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity) permanently
  - Set Prosperity: 100
- (If Modifier: [Prospering Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
  - Remove Modifier: [Prospering Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity)
  - Set Prosperity: 0

# Decrease Visibility
- (If: Visibility > 0)
  - 50%: 
    - -1 Visibility
  - 20% x1.5 (If Trait: Deceitful, Paranoid, Patient, Schemer) x1.25 (If: Intrigue > 11) x1.25 (If: Intrigue > 13) x1.25 (If: Intrigue > 15)
    - -2 Visibility
  - 15% x Same as Above
    - -3 Visibility
  - 10% x Same as Above
    - -4 Visibility
  - 5% x Same as Above
    - -5 Visibility
  - (If: Visibility > 0)
    - Set Visibility: 0
- (If Modifier: [Highly Suspicious](Modifiers#Highly-Suspicious))
  - Remove Modifier: [Highly Suspicious](Modifiers#Highly-Suspicious)
  - Add Modifier: [Under Suspicion](Modifiers#Under-Suspicion)
  - [Less Suspicious Event](Events-Society-Relations#Less-Suspicious)
- (If Modifier: [Under Suspicion](Modifiers#Under-Suspicion))
  - Remove Modifier: [Under Suspicion](Modifiers#Under-Suspicion)
  - [Less Suspicious Event](Events-Society-Relations#Less-Suspicious)

# Downgrade Seer
- None => [Hesitant Seer](Modifiers#Hesitant-Seer)
- [Confident Seer](Modifiers#Confident-Seer) => [Aspiring Seer](Modifiers#Aspiring-Seer)
- [Aspiring Seer](Modifiers#Aspiring-Seer) => [Hesitant Seer](Modifiers#Hesitant-Seer)
- [Hesitant Seer](Modifiers#Hesitant-Seer) => [Distraught Seer](Modifiers#Distraught-Seer)
- [Distraught Seer](Modifiers#Distraught-Seer) => Resets to 2555 days

# Impregnate
- (If: Opposite Sex)
  - (If Either: Female AND Age < 45 AND Health > 2 AND (Not: Pregnant) AND (Not Other Trait: Eunuch))
    - ((Not: Self Married) OR (If: Self Consort/Spouse with Other))
      - [pollinate](https://ck2.paradoxwikis.com/Console_commands)
    - (If: Self Married And (Not: Self Consort/Spouse with Other))
      - [cuckoo](https://ck2.paradoxwikis.com/Console_commands)

# Increase Depopulation
- (Not Modifier: [Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - 5%: (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `nomad`/`tribal` AND [num_of_settlements](https://ck2.paradoxwikis.com/Conditions) < 3) 1500%, (If: [hospital_level](https://ck2.paradoxwikis.com/Conditions) > 0) 150%
    - _
  - 95%: (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `city`/`temple`/`castle`/`tribal`
    - Set Prosperity: 0
    - Remove Modifier: [Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity)
    - Add modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
- (If Modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - 20% (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `nomad`/`tribal` AND [num_of_settlements](https://ck2.paradoxwikis.com/Conditions) < 3) 400%, (If: [hospital_level](https://ck2.paradoxwikis.com/Conditions) > 0) 140%
    - _
  - 80% (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `city`/`temple`/`castle`/`tribal`
    - Remove Modifier: [Minor Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
    - Add modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
- (If Modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation))
  - 40% (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `nomad`/`tribal` AND [num_of_settlements](https://ck2.paradoxwikis.com/Conditions) < 3) 150%, (If: [hospital_level](https://ck2.paradoxwikis.com/Conditions) > 0) 120%
    - _
  - 60% (If: [holding_type](https://ck2.paradoxwikis.com/Conditions) `city`/`temple`/`castle`/`tribal`
    - Remove Modifier: [Significant Depopulation](Modifiers#MinorSignificantSevere-Depopulation)
    - Add modifier: [Severe Depopulation](Modifiers#MinorSignificantSevere-Depopulation)

# Increase Prosperity
- (Not Modifier: [Depopulation](Modifiers#MinorSignificantSevere-Depopulation) OR [Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
  - Add Modifier: [Prospering Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity) permanently
  - Set Prosperity: 100
- (If Modifier: [Prospering Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))
  - Add Modifier: [Flourishing Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity) permanently
  - Set Prosperity: 250
- (If Modifier: [Flourishing Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity))Prosperity))
  - Add Modifier: [Booming Prosperity](Modifiers#ProsperingFlourishingBooming-Prosperity) permanently
  - Set Prosperity: 500

# Remove Rain Modifier
- Remove Modifier: [Africa Drought](Modifiers#Africa-Drought)
- Remove Modifier: [Africa Drought Risk](Modifiers#Africa-Drought-Risk)
- Remove Modifier: [Africa Heavy Rain](Modifiers#Africa-Heavy-Rain)
- Remove Modifier: [Africa Light Rain](Modifiers#Africa-Light-Rain)

# Remove Scrying Omen
- Remove Modifier: [Distressing Vision](Modifiers#Distressing-Vision)
- Remove Modifier: [Encouraging Vision](Modifiers#Encouraging-Vision)
- Remove Modifier: [Fearful Vision](Modifiers#Fearful-Vision)
- Remove Modifier: [Pleasing Vision](Modifiers#Pleasing-Vision)
- Remove Modifier: [Reassuring Vision](Modifiers#Reassuring-Vision)
- Remove Modifier: [Upsetting Vision](Modifiers#Upsetting-Vision)
- Remove Cooldown: Scrying
- Remove Event: [Something Good Happens](Events-Hermetics#Something-Good-Happens)
- Remove Event: [Something Bad Happens](Events-Hermetics#Something-Bad-Happens)
- Remove Event: [Nothing Happened](Events-Hermetics#Nothing-Happened)

# Unprotected Sex
- Chance: 50%
  - venereal_disease_effect
- Chance: 10%
  - +100% (If Self/Other: [Fertile Trigger](Triggers#Fertile))
  - -50% (If Self/Other: [Infertile Trigger](Triggers#Infertile))
  - [Impregnate Effect](#Impregnate)

# Upgrade Seer
- None => [Aspiring Seer](Modifiers#Aspiring-Seer)
- [Distraught Seer](Modifiers#Distraught-Seer) => [Hesitant Seer](Modifiers#Hesitant-Seer)
- [Hesitant Seer](Modifiers#Hesitant-Seer) => [Aspiring Seer](Modifiers#Aspiring-Seer)
- [Aspiring Seer](Modifiers#Aspiring-Seer) => [Confident Seer](Modifiers#Confident-Seer)
- [Confident Seer](Modifiers#Confident-Seer) => Resets to 2555 days
