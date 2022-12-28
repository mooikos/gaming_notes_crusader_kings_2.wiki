# Ask Courtiers to Leave

Prerequisites
- [Court Size Limit Game Rule](Game-Rules#Court-Size-Limit) is `on`
- [has_full_court](https://ck2.paradoxwikis.com/Conditions), Ruler
- Courtier > 2: Adult
- Not Courtier > 2: ([has_minor_title](https://ck2.paradoxwikis.com/Conditions), [Important Character to Self Trigger](Triggers#Important-Character-to-Self), [is_councillor](https://ck2.paradoxwikis.com/Conditions), [is_heir](https://ck2.paradoxwikis.com/Conditions), [is_landed](https://ck2.paradoxwikis.com/Conditions), [prisoner](https://ck2.paradoxwikis.com/Conditions)) OR ((Not: Landed) AND Married) OR (Not Child: Of Self OR [Important Character to Self Trigger](Triggers#Important-Character-to-Self))

Outcomes
- [Great Exodus Event](Events-Court-Maintenance#Great-Exodus)

# Pick Patron Deity

Cost
- 25 Piety

Prerequisites
- Every 10 years
- Adult
- Not: Prisoner
- Religion (Reformed): Baltic, Finnish , Slavic, West African

Outcomes
- Remove Modifier: [Follower of XYZ](Modifiers)
- (If: Baltic) [Pick Patron Deity Baltic Event](Events-Ancestors-Worship#Pick-Patron-Deity-Baltic)
- (If: Finnish) [Pick Patron Deity Finnish Event](Events-Ancestors-Worship#Pick-Patron-Deity-Finnish)
- (If: Slavic) [Pick Patron Deity Slavic Event](Events-Ancestors-Worship#Pick-Patron-Deity-Slavic)
- (If: West African) [Pick Patron Deity West African Event](Events-Ancestors-Worship#Pick-Patron-Deity-West-African)
- Wait for 10 days
  - [Main Deity Event](Events-Ancestors-Worship#Main-Deity)

# Worship the Ancestors

Prerequisites
- Every 10 years
- Adult, Landed
- Not: [Inaccessible Trigger](Triggers#Inaccessible), [is_occupied](https://ck2.paradoxwikis.com/Conditions), Prisoner, War
- Religion (Reformed): Baltic, Finnish , Slavic, Tengri, West African

Outcomes
- [Worship the Ancestors Event](Events-Ancestors-Worship#Worship-the-Ancestors)