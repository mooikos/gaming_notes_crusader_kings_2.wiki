# Spouse Visit

*[target_spouse.GetTitledName], the [target_spouse.GetHusbandWife] of [target_ruler.GetTitledName], has been spending..*

Prerequisites
- Independent, Ruler
- Not: [controls_religion](https://ck2.paradoxwikis.com/Conditions), [holy_order](https://ck2.paradoxwikis.com/Conditions), [Inaccessible Trigger](Triggers#Inaccessible), [is_landless_type_title](https://ck2.paradoxwikis.com/Conditions), Mercenary, Prisoner
- Not Trait: Incapable
- Ruler: Same as Above AND (Wife: (Not: ~ Same as Above) AND (Not Trait: Same as Above)) AND ([is_landed](https://ck2.paradoxwikis.com/Conditions), [is_within_diplo_range](https://ck2.paradoxwikis.com/Conditions) Self)
- Not Ruler: Same as Above AND ([has_non_aggression_pact_with](https://ck2.paradoxwikis.com/Conditions) Self, [war_with](https://ck2.paradoxwikis.com/Conditions) Self)
- Not Trait Ruler: Same as Above

Outcomes
- Wait for 3 days
  - [Suggest Non-Aggression Event](#Suggest-Non-Aggression)
- _
  - _

# Suggest Non-Aggression

*Dear [target_ruler.GetTitledName],\nDuring your [target_ruler.GetHusbandWifeOpp]'s leisure visit in..*

Outcomes
- _
  - Add Modifier: [In a Pact of Non-Aggression](Modifiers#In-a-Pact-of-Non-Aggression)
  - Add Modifier: [In a Pact of Non-Aggression](Modifiers#In-a-Pact-of-Non-Aggression)
  - Wait for 3 days
    - *Dear [Root.GetTitledName],\n\nIf this agreement can lead to a better understanding between our peoples..* 
- _
  - Wait for 3 days
    - *Dear [Root.GetTitledName],\n\nI am glad to hear you are well and that my [target_ruler.GetHusbandWifeOpp]'s visit..*