# Towards Uncouth

*While all this time spent outside is undoubtedly good for my health, it has not worked..*

*While my training has greatly improved my physical prowess and my skills in combat, it has not had a..*

Requirements
- Not: Incapable, Prisoner
- Not Trait: Uncouth
- Focus: Hunting, War

Chances
- x0.25 each ((Not: [is_ruler](https://ck2.paradoxwikis.com/Conditions)) AND (If Spouse: [real_tier](https://ck2.paradoxwikis.com/Conditions) is EMPEROR))
- x0.5  each (If Trait: Proud) ((Not: [is_ruler](https://ck2.paradoxwikis.com/Conditions)) AND (If Spouse: [real_tier](https://ck2.paradoxwikis.com/Conditions) is KING))
- x1.25 each (If Trait: Humble) (If: [is_landed](https://ck2.paradoxwikis.com/Conditions)) (If: age > 19) (If: age > 29) (If: age > 39)
- x1.5  each (If Trait: Slothful)
- x1.75 each (If: [in_command](https://ck2.paradoxwikis.com/Conditions) AND [war](https://ck2.paradoxwikis.com/Conditions))

Outcomes
- (If Trait: Proud)
  - Add Trait: Stressed
- _
  - (If Trait: Groomed)
    - Remove Trait: Groomed
  - (Not Trait: Groomed)
    - Add Trait: Uncouth
