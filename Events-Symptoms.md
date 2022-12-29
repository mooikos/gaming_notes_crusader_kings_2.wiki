# Sick Children or Spouses

*These are dark days. My [GetFromRelation], [From.GetTitledFirstName], has been growing..*

*These are dark days. My [GetFromRelation], [From.GetTitledFirstName], has been beset by..*

*My [GetFromRelation], [From.GetTitledFirstName], has not been quite [From.GetHerselfHimself] lately..*

*Recently I have noticed the pitiful state of my [GetFromRelation], [From.GetTitledFirstName]. I have..*

*... sickness XYZ*

Prerequisites
- Not Trait: In Hiding
- Target: [Disease Trigger](Triggers#Disease)

Outcomes
- (If: Has Not Searched for a Physician in last 3 Years) AND (Not: [is_nomadic, is_tribal](https://ck2.paradoxwikis.com/Conditions) AND [Court Physician](https://ck2.paradoxwikis.com/Honorary_titles#General_titles)))
  - Wait for 11-41 days
    - [Found a Court Physician Event](Events-Physician#Found-a-Court-Physician)
- (If: [Court Physician](https://ck2.paradoxwikis.com/Honorary_titles#General_titles))
  - _
- (If: [is_nomadic, is_tribal](https://ck2.paradoxwikis.com/Conditions) AND (Not: [Court Physician](https://ck2.paradoxwikis.com/Honorary_titles#General_titles)))
  - Give Court Physician Title: Best Matching Physician
- (If Target: Prisoner)
  - _
- _
  - Disable Relative Illness Notification