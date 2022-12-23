# Inspecting

Find the events files in:
- `cd /Users/FIRSTNAME.LASTNAME/Library/Application\ Support/Steam/steamapps/common/Crusader\ Kings\ II/events`
Copy the the folder and remove any not needed file:
```
find . -name "*.bak" -type f -delete
find . -name "*.dds" -type f -delete
find . -name "*.mp3" -type f -delete
find . -name "*.ogg" -type f -delete
find . -name "*.png" -type f -delete
find . -name "*.tga" -type f -delete
find . -name "*.wav" -type f -delete
```

# List

- [Ambition](Events-Ambitions)

# Template

```
# Sub-Category

## Sub-Sub-Category

### Event Name

Prerequisites
- Prerequisite 1
- Prerequisite 2

Outcomes
- Outcome 1
- Outcome 2

Options
- (Needs Trait)
  - Outcome 1
- _
  - Outcome 2

*# Part 1*
Prerequisites
..

Outcomes
..

*# Part 2*
..
```