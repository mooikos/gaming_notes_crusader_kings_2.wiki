# List

- [Alliance](Events-Alliance)
- [Ancestors Worship](Events-Ancestors-Worship)
- [African](Events-African)
- [Birth](Events-Birth)
- [Chancellor Intrigue](Events-Chancellor-Intrigue)
- [Chancellor Learning](Events-Chancellor-Learning)
- [Chancellor Stewardship](Events-Chancellor-Stewardship)
- [Chancellors Good](Events-Chancellors-Good)
- [Court Maintenance](Events-Court-Maintenance)
- [Education](Events-Education)
- [Expansion Holy Fury](Events-Holy-Fury)
- [Expansion The Reaper's Due](Events-The-Reapers-Due)
- [Focus](Events-Focus) (and Ambitions)
- [Health](Events-Health)
- [Hermetics](Events-Hermetics)
- [On Action](Events-On-Action)
- [Pet](Events-Pet)
- [Physician](Events-Physician)
- [Society Relations](Events-Society-Relations)
- [Symptoms](Events-Symptoms)
- [Traits](Events-Traits)

# Template

```
# Sub-Category

## Sub-Sub-Category

### Event Name

Prerequisites
- Prerequisite 1
- Prerequisite 2

Outcomes
- (Needs Trait) / (if Trait)
  - (if Trait) Outcome 1 for X days / permanent
  - Outcome 2
- _
  - Outcome 3

*# Part 1*
Prerequisites
..

Outcomes
..

*# Part 2*
..
```

# Interesting Official Wiki pages:

- https://ck2.paradoxwikis.com/Console_commands
- https://ck2.paradoxwikis.com/Event_modding
- https://ck2.paradoxwikis.com/Scopes

# Inspecting

Find the events files in:
- `cd /Users/FIRSTNAME.LASTNAME/Library/Application\ Support/Steam/steamapps/common/Crusader\ Kings\ II/events`
- Copy the the folder and remove any not needed file:
```
find . -name "*.bak" -type f -delete
find . -name "*.dds" -type f -delete
find . -name "*.mp3" -type f -delete
find . -name "*.ogg" -type f -delete
find . -name "*.png" -type f -delete
find . -name "*.tga" -type f -delete
find . -name "*.wav" -type f -delete
```