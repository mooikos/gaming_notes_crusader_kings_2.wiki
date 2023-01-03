# Court Physician Wants to Write a Book

*My court physician [physician.GetTitledFirstName] has shared some of [physician.GetHerHis] latest ideas with me. I do not..*

Requirements
- Age > 15
- Not: Incapable, Prisoner
- Court Physician: Not Already done this

Outcomes
- _
  - -0.2 x Yearly Income (Min: -20)
  - Add Modifier Court Physician: [Grateful](Modifiers#Grateful) for 5 years
  - Wait for 3 days
    - Court Physician: Get the Above Gold
    - _
      - 15% x1.5 (If: [Smart Trigger](Triggers#Smart)) x1.5 (If: [Physician Good Trigger](Triggers#Physician-Good)) x1.2 (If: Learning > 14) x1.2 (If: Learning > 19) x1.2 (If: Learning > 24) x0.8 (If: Learning < 15) x0.8 (If: Learning < 10)
        - Create Book: Great 1/2/3
      - 35% x1.2 (If: Learning > 14) x1.2 (If: Learning > 19) x1.2 (If: Learning > 24) x0.8 (If: Learning < 15) x0.8 (If: Learning < 10)
        - Create Book: Good
      - 35%
        - Create Book: Meh
      - 15% x1.5 (If: [Dumb Trigger](Triggers#Dumb)) x1.5 (If: [Physician Bad Trigger](Triggers#Physician-Bad)) x0.8 (If: Learning > 14) x0.8 (If: Learning > 19) x0.8 (If: Learning > 24) x1.2 (If: Learning < 15) x1.2 (If: Learning < 10)
        - Create Book: Bad
      - Wait for 400 days 
        - RIP.4032
        - *[physician.GetTitledFirstName] has published [physician.GetHerHis] work on ..*
        - *[physician.GetTitledFirstName] has published the results from [physician.GetHerHis] medical investigations. The..*
        - *[physician.GetTitledFirstName] has published [physician.GetHerHis] new theory..*
        - (If: Great Book)
          - (Not Physician Trait: Physician)
            - Add Trait Physician: Physician
          - Physician: +2 Learning
          - Liege: +100 Prestige
          - Add Modifier Liege: [Impressed](Modifiers#Impressed)
        - (If: Good Book)
          - Liege: +1 Learning
        - (If: Meh Book)
          - _
        - (If: Bad Book)
          - (Not: [Dumb Trigger](Triggers#Dumb))
            - Add Trait Physician: Dull
          - Liege: -50 Prestige
          - Add Modifier Liege: [Disappointed](Modifiers#Disappointed)
      - Wait for 401 days
        - RIP.4033
- _
  - Add Modifier Court Physician: [Disappointed](Modifiers#Disappointed) for 5 years