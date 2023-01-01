# Rain/Drought

**

Prerequisites
- Age > 15
- Not: Incapable, Prisoner
- Province: [Central/East/West Africa](Geography#CentralEastWest-africa) AND [Africa Has Rain/Drought](Triggers#Africa-Has-RainDrought)

Outcomes
- 10% (If Capital: [Africa Heavy/Light Rain](Modifiers#Map)) AND (If: [Mostly Heavy/Light Rain](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought/Drought Risk](Effects#Calculate-Weather-Status))
  - HF.15110
- 10% ((If Modifier: [Africa Prosperity Festival / Rain Dance Rituals](Modifiers#Africa-Prosperity-Festival)) AND (If Capital: [Africa Heavy/Light Rain](Modifiers#Map))) x1.5 (If: [Mostly Heavy/Light Rain](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought/Drought Risk](Effects#Calculate-Weather-Status))
  - HF.15101
- 10% ((Not Modifier: [Africa Prosperity Festival / Rain Dance Rituals](Modifiers#Africa-Prosperity-Festival)) AND (If Demesne: [Africa Light Rain](Modifiers#Map) for < 50 years)) x1.5 (If: [Mostly Heavy/Light Rain](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought/Drought Risk](Effects#Calculate-Weather-Status))
  - HF.15102
- 10% (If: [Mostly Heavy Rain](Effects#Calculate-Weather-Status) for < 3 years AND Buildings > 0 AND (Any Demesne: 3 Counts in Court)) x1.5 (If: [Mostly Heavy Rain](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought/Drought Risk / Light Rain](Effects#Calculate-Weather-Status))
  - HF.15121
- 10% (If Demesne: [Africa Heavy Rain](Modifiers#Map) for < 6 years AND [has_artifact_flag](https://ck2.paradoxwikis.com/Conditions)) x1.5 (If: [Mostly Heavy Rain](Effects#Calculate-Weather-Status)) x1.5 (If Capital: [Africa Heavy Rain](Modifiers#Map)) x0.1 (If: Had already HF.15123)
  - HF.15123 (Change in the conditions above too)
- 10% ((If Demesne: [Africa Heavy Rain](Modifiers#Map) for < 9 years) AND (If Artifact: Weapon OR Armour)) x1.5 (If: [Mostly Heavy Rain](Effects#Calculate-Weather-Status)) x1.5 (If Capital: [Africa Heavy Rain](Modifiers#Map)) x1.5 (If: Artifacts > 4) x0.1 (If: Had already HF.15124)
  - HF.15124
- 10% (If Demesne: [Africa Drought Risk](Modifiers#Map) AND (Not Modifier: [Africa Prosperity Festival / Rain Dance Rituals](Modifiers#Africa-Prosperity-Festival))) x1.5 (If: [Mostly Drought/Drought Risk](Effects#Calculate-Weather-Status))
  - HF.15103
- 10% (If: [Mostly Drought/Drought Risk](Effects#Calculate-Weather-Status) AND (Not: [Mostly Heavy/Light Rain](Effects#Calculate-Weather-Status)) AND (If Province: [Africa Drought/Drought Risk](Modifiers#Map) AND (Not Province: [Local Relief Efforts Modifier](Modifiers#Local-Relief-Efforts)))) AND (Not Capital: [Africa Drought Risk](Modifiers#Map) AND [Local Relief Efforts Modifier](Modifiers#Local-Relief-Efforts))) x1.5 (If: [Mostly Drought](Effects#Calculate-Weather-Status))
  - HF.15111
- 10% (If Demesne: [Africa Drought](Modifiers#Map) for < 1 year AND (Not: Slow Fever)) x1.5 (If: [Mostly Drought](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought Risk / Light/Heavy Rain](Effects#Calculate-Weather-Status))) x0.5 (If Demesne: ([Africa Drought](Modifiers#Map) AND (Not: HF.15?))) x1.5 (If: [Africa Drought](Modifiers#Map) for < 1 year)
  - HF.15122 (also above remove)
- 10% (If Demesne: [Africa Drought](Modifiers#Map) < for < 2 years) x2 (If: [Mostly Drought](Effects#Calculate-Weather-Status) AND (Not: [Mostly Drought Risk / Light/Heavy Rain](Effects#Calculate-Weather-Status))) x0.5 (If Demesne: ([Africa Drought](Modifiers#Map) AND (Not: HF.15?))) x0.5 (Not Demesne: ([Africa Drought Risk](Modifiers#Map) AND [Local Relief Efforts Modifier](Modifiers#Local-Relief-Efforts)))
  - HF.15125
- 10% _
  - _





