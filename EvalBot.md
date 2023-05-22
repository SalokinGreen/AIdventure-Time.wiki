Your gameplay is supervised by a secret Game Master. They write your world's lore, create items for you, determine how hard an action is, and more!
The EvalBot has many different structures based on part and genre. It will shuffle the context entries and build together the context to evaluate your story.
## Auto Lore
It's a two step process. First the Lore Finder and then the Lore Writer.
### Lore Finder
it checks the context for anything interesting and writes the keys down.
```
***
"Do you job!" The man screams at you in broken Common. "Do you job or I'll have you flayed alive! Do you hear me?"
Tears form in your eyes as you turn around, seeing the great boulder before you.
----
Lore Finder
Process: Broken Common is special. Lore is common.
Lore: common
```
### Lore Writer
The Lore Writer takes the keys that was found by the Lore Finder and writes the lore for them.
```
***
"Do you job!" The man screams at you in broken Common. "Do you job or I'll have you flayed alive! Do you hear me?"
Tears form in your eyes as you turn around, seeing the great boulder before you.
----
Lore Writer
Topic: broken common
Keywords: broken common
Lore: Broken common is a language spoken by a small tribe of goblins on the outskirts of the elven kingdom of Avalon. It was created from bits and pieces of many languages, including elvish, gnomish, and dwarven.
```
## Damage
Taking damage is a 3 steps process. It checks the AI output for damage keys, and if it finds it, it checks how much damage was received, if any at all.
### Damage Detector
First it checks the damage keys that depends on the genre. Like 'stabs' or 'fire'.
### Damage Finder
If a damage key was found, it goes through the process of determining the damage:
- None
- Low
- Medium
- High
```
***
"Do you job!" The man screams at you in broken Common. "Do you job or I'll have you flayed alive! Do you hear me?"
Tears form in your eyes as you turn around, seeing the great boulder before you.
----
Player Health Detector
Process: The player did not fight. The player did not take damage. The damage is none.
Player Damage Taken: none
```
### Damage Calculation
Based on the AI output, and difficulty, the damage is rolled for between 0 and 20.
## DC
Finding out the skill check DC is a 1 step process. It takes the current context and the AI chooses a DC between:
- 5
- 10
- 15
- 20
- 25
```
***
Sweat rolls down your body. You can feel the cool night air on your skin, but it's not enough to quell your raging temperature. The only thing that keeps you from passing out is the steady stream of adrenaline running through your veins.
> You continue your job and lift the water bucket.
Process: A bucket of water is light. Working while almost passing out makes it harder. Lifting this light things is DC 15.
DC: 15
```
## Item Creator
Currently the item creator is just a 1 step process, creating the item, but putting a step before that to determine if an item was actually gained.
### Item Creation
First the quality is rolled for based on your level. Available qualities:
- Common
- Amazing
- Rare
- Epic
- Legendary
Then based on the quality a word is taken, like 'shinny'.
Then a word based on the genre is added to it, like 'elven'.
The uses and further detail are created by the AI based on those.
```
***
> You sneak into the dungeon.
You sneak past the skeletons and zombies at the entrance, and enter the dungeon. The place is enormous; it must span several levels. The first floor looks pretty normal, with some stairs leading down to deeper parts of the dungeon. A sign in front of an opening says "First Floor".
> You look for treasures.
You hear a noise coming from upstairs, and then something drops onto the ground. As you approach the stairwell, you realize it was a skull. There are three more up there now too. Then you notice each skeleton has a treasure chest next to it.
> You kill the skeletons.
You grab your sword out of your pack and go after the skeletons. They're easy enough to deal with once you get close enough. You swing your sword at them and take care of all of them taking no damage yourself. You notice that one sword has a golden shine and an emerald-like gemstone set into its hilt, while another has a blue gem in its hilt. The third is plain black metal.
> Pick up the sword.
----
Item Generator
Attributes: amazing, shinny, dwarven
Name: Dwarven Sword
Verbs: use your sword, with your sword, stab, swing, attack
Item Description: This ancient dwarven blade will cut through any foe
```
#### Name
The name is used for the item
### Attributes
The attributes are rolled for and used for item creation. Might be used for future features.
### Verbs
The verbs are the keywords that the item creator gives it.
### Item Description
Used as description which is put into the context when you use that item.