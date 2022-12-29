# Hunt Apostates

*Apostate Found*

Prerequisites
- Chancellor Action: Hunt Apostates
- Age > 15, Learning Chancellor Job
- Not: [Accused of Apostasy Modifier](Modifiers#Accused-of-Apostasy), [Bedridden Modifier](Modifiers#Bedridden), [In Seclusion Modifier](Modifiers#In-Seclusion), Incapable, Prisoner
- Realm Character:
  - [is_in_society](https://ck2.paradoxwikis.com/Conditions), [society_is_criminal](https://ck2.paradoxwikis.com/Conditions)
  - (Not: Self, Liege, [same_society_as](https://ck2.paradoxwikis.com/Conditions) Self/Liege)
  - Either
    - ([Highly Suspicious Modifier](Modifiers#Highly-Suspicious) OR [Under Suspicion Modifier](Modifiers#Under-Suspicion)) AND ([Devil Worshipper Trigger](Triggers#Devil-Worshipper) OR (Not: [Secret Self/Liege Religion Trigger](Triggers#Secret-SelfLiege-Religion)))
    - Age > 15 AND [has_secret_religion](https://ck2.paradoxwikis.com/Conditions) AND (Not: [Secret Self/Liege Religion Trigger](Triggers#Secret-SelfLiege-Religion))
    - Age > 15 AND [Devil Worshipper Trigger](Triggers#Devil-Worshipper) AND (Not: ([Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion)) AND (Self: Learning > 15 OR (Learning > 11 AND [Dominican Order Society](https://ck2.paradoxwikis.com/Societies#Monastic_Society_Details)))
    - Age > 15 AND (Not: [Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion), [has_secret_religion](https://ck2.paradoxwikis.com/Conditions)) AND (Not: [higher_tier_than](https://ck2.paradoxwikis.com/Conditions) Baron AND (Learning < 8 OR [Dumb Trigger](Triggers#Dumb))

Chance
- Average Wait Time 100 Months x 0.75 (If: [Dominican Order Society](https://ck2.paradoxwikis.com/Societies#Monastic_Society_Details)) x 2 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 10%) x 1.5 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 20%) x 1.25 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 30%) x 1.25 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 40%) x 1.25 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 50%) x 0.9 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) > 59%) x 0.9 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) > 69%) x 0.9 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) > 79%) x 0.9 (If: [religion_authority](https://ck2.paradoxwikis.com/Conditions) < 89%)

Outcomes
- Mark Target: Extremely Suspect / Moderate Suspect / Secret Religion / No Suspicion / Innocent
- First of:
  - (If: Learning < 8 OR [Dumb Trigger](Triggers#Dumb))
    - 20% Trigger Innocent x 1.25 (If: Learning < 2) x 1.25 (If: Learning < 4) x 1.25 (If: Learning < 6) x 1.25 (If: Learning < 8)
  - (If: [Highly Suspicious Modifier](Modifiers#Highly-Suspicious))
    - Trigger Extremely Suspect
  - (If: [Under Suspicion Modifier](Modifiers#Under-Suspicion))
    - 30% Trigger Moderate Suspect x 0 (If: Visibility < 19) x 1.25 (If: Learning > 9) x 1.25 (If: Learning > 11) x 1.25 (If: Learning > 13) x 1.25 (If: Learning > 15) x 1.25 (If: Learning > 17) x 1.25 (If: Learning > 19) x 1.25 (If: Learning > 21) x 1.25 (If: [Dominican Order Society](https://ck2.paradoxwikis.com/Societies#Monastic_Society_Details))
  - (If: [has_secret_religion](https://ck2.paradoxwikis.com/Conditions))
    - 25% Trigger Secret Religion x (Same as Above
  - (If: [Devil Worshipper Trigger](Triggers#Devil-Worshipper))
    - 25% Trigger No Suspicionx x 1.25 (If: Learning > 17) x 1.25 (If: Learning > 19) x 1.25 (If: Learning > 21) x 1.25 (If: [Dominican Order Society](https://ck2.paradoxwikis.com/Societies#Monastic_Society_Details))
  - 5% Trigger Innocent x 1.25 (If: Learning < 2) x 1.25 (If: Learning < 4) x 1.25 (If: Learning < 6) x 1.25 (If: Learning < 8) x 1.25 (If: [Dumb Trigger](Triggers#Dumb))

*(Part 2) After taking statement from a few child witnessess and concerned peasants, you have gathered some evidence pointing..*

*After taking statement from multiple witnessess and closely examining [accused_apostate.GetHerHis] every move..*

*While spying on [accused_apostate.GetBestName] you have found numerous heretical trinkets and books. All together..*

Outcomes
- _
  - Add Modifier Target: [Hate](Modifiers#Hate) Self for 100 years
  - Add Nickname
    - 500%: _
    - 50% Each: The Cleansing Flame, The Inquisitor, The Purifier, The Witch Hunter
  - Trigger Part 3 for Liege
- (If Exist: [is_rival] AND (Not: Liege)) AND (Trait: Deceitful)
  - Trigger Part 3 on Rival for Liege

*(Part 3) [Root.GetLordSpiritualName] [Root.job_spiritual.GetFirstName] bursts into your [Root.GetChamber], flanked by several..*

Outcomes
- _
  - Kill Target
  - [Add Kinslayer Effect](Effects#Add-Kinslayer) (Will Not if not Family)
  - Add Modifier Target: [Accused of Apostasy](Modifiers#Accused-of-Apostasy) Self permanently
  - (If: ([Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion)) AND [Devil Worshipper Trigger](Triggers#Devil-Worshipper))
    - Add Modifier Target: [Known Demon Worshipper](Modifiers#Known-Demon-Worshipper) permanently
  - (Not: ([Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion)) OR[Devil Worshipper Trigger](Triggers#Devil-Worshipper)
    - Add Modifier Target: [Branded Apostate](Modifiers#Branded-Apostate) permanently
  - (If [Religion allows Excommunication](https://ck2.paradoxwikis.com/Religion#List_of_religions))
    - Add Trait Target: Excommunicated
  - +10 Piety
  - Add Nickname
    - 500%: _
    - 5% Each: The Cleansing Flame, The Inquisitor, The Purifier, The Witch Hunter
  - *Curse that damned [my_liege.GetLordSpiritualName], [my_liege.job_spiritual.GetFullName]! [my_liege.job_spiritual.GetSheHeCap] and..*
  - Target Society: [is_close_relative, is_friend, same_realm]
    - [Society Member Caught Event](#Society-Member-Caught)
- _
  - Imprison Target
  - Same Target Modifiers as Above
  - *Curse that damned [my_liege.GetLordSpiritualName], [my_liege.job_spiritual.GetFullName]! [my_liege.job_spiritual.GetSheHeCap] and..*
  - Target Society: [is_close_relative, is_friend, same_realm]
    - [Society Member Caught Event](#Society-Member-Caught)
- _
  - Same Target Modifiers as Above
  - *Curse that damned [my_liege.GetLordSpiritualName], [my_liege.job_spiritual.GetFullName]! [my_liege.job_spiritual.GetSheHeCap] and..*
  - Target Society: [is_close_relative, is_friend, same_realm]
    - [Society Member Caught Event](#Society-Member-Caught)
- _
  - Add Modifier Target: [Accused of Apostasy](Modifiers#Accused-of-Apostasy) Self for 10 years
  - Add Modifier Chancellor Learning: [Outraged](Modifiers#Outraged) for 10 years
  - -10 Piety
  - *Curse that damned [my_liege.GetLordSpiritualName], [my_liege.job_spiritual.GetFullName]! [my_liege.job_spiritual.GetSheHeCap] and..*

# Society Member Caught

*Disaster! Your fellow member of [Root.Society.GetName], [From.GetBestName], has been caught by..*

Outcomes
- (If Trait: Paranoid)
  - [Decrease Visibility Effect](Effects#Decrease-Visibility)
- _
