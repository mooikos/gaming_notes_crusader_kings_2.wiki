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
    - Age > 15 AND [Devil Worshipper Trigger](Triggers#Devil-Worshipper) AND (Not: ([Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion)) AND (Self: Learning > 15 OR (Learning > 11 AND [Dominican Order Society](https://ck2.paradoxwikis.com/Societies#Monastic_Society_Details)
    - Age > 15 AND (Not: [Highly Suspicious Modifier](Modifiers#Highly-Suspicious), [Under Suspicion Modifier](Modifiers#Under-Suspicion), [has_secret_religion](https://ck2.paradoxwikis.com/Conditions)) AND (Not: [higher_tier_than](https://ck2.paradoxwikis.com/Conditions) Baron AND (Learning < 8 OR [Dumb Trigger](Triggers#Dumb))
