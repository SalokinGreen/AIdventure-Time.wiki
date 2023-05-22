The stats determine the actions you roll for.
## Leveling Up
The cost of leveling up depends if the stat is a primary or secondary stat.
### Primary
Cost = 3 * (Current Level ^ Difficulty)
### Secondary
Cost = 1 + (Current Level * Difficulty)
## Structure
### Name
The name of the stat.
### Description
It's description
### Level
The level is used as bonus for the roll. Level 3 would give you a +3.
### Type
Primary or Secondary. Makes the level up cost.
### Keywords
The keywords that trigger the skill check, like 'punch'.
### Priority
The stat with the higher priority is used when more stats have the same keyword triggered.
### Co
What other stats level are used for the skill check.
### Outcomes
You have to guide the AI for either success or failure. A message gets inserted for the AI to know what's going on. Make the messages more descriptive to keep the AI away from falling in a game log like style.
#### Failure
The message that gets inserted when you fail. '[ Your weapon handling is very poor and you're clumsy. ]
#### Success
The message that gets inserted when you succeed. '[ Your a master of your weapon. ]'