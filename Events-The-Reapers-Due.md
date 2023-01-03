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
      - (If Self is Liege) Wait for 400 days 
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
      - (If Self is Physician) Wait for 401 days
        - RIP.4033
        - *I have published my work on the four humors. My ideas about black bile, phlegm, blood and yellow..*
        - *I have published my work on herbalism and signatures. My ideas about how herbs can be used to..*
        - *I have published my work on miasma. My ideas about how corrupted air emanates from rotting organic matter and causes..*
        - *I have published the results from my medical investigations. Unfortunately the book has not received any notable attention..*
        - *After months of frustration the funds supplied by my patron [FromFrom.GetTitledFirstName] ran out and I was..*
        - *Finally I had published the book on my new theories, my gift to the world of medicine, but the other scholars simply..*
        - (If: Great Book)
          - (If Trait: Physician)
            - +2 Learning
          - (Not Trait: Physician)
            - Add Trait: Physician
          - Add Modifier Liege: [Impressed](Modifiers#Impressed)
        - (If: Good Book)
          - +1 Learning
        - (If: Meh Book)
          - _
        - (If: Bad Book)
          - (Not [Dumb Trigger](Triggers#Dumb))
            - Add Trait: Dull
          - -50 Prestige
          - Add Modifier Liege: [Disappointed](Modifiers#Disappointed)
        - Wait for 10 days
          - Remove Having Created a Book
- _
  - Add Modifier Court Physician: [Disappointed](Modifiers#Disappointed) for 5 years