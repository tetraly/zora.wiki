# ZORA Extras
## Items
These flags will change how items are located, added, changed, and/or distributed.
### Progressive Items
Swords, candles, arrows, rings, boomerangs, and pegasus boots upgrade one level at a time: each one found or bought gives the next level you lack. A shop sells each upgrade once.
Example: You will need to find/purchase the wood arrows to be able to find/purchase the silver arrows. 

### Shop Items in the Item Pool
The wooden arrows, blue candle, blue ring and bait join the shuffled major items, one bait for each hungry Goriya. 

A shop may sell the item that takes their place. With one Goriya, the other shop's bait becomes a fairy costing 20-40 rupees. Bait stacks, and the logic counts it only once every bait is found, so no Goriya can eat the one another needs.

### Randomize Magical Sword

The magical sword joins the shuffled major items, and the magical-sword cave offers whatever item lands there, and the cave's own text names that item. 

The cave may ask for at most 12 hearts: turn Change Sword Hearts off, or set the hearts cap below to 12 or lower. The logic counts the heart containers you can reach without the cave's item, plus the heart containers of all but two of the take-any caves you can reach.

### Magical-sword hearts 

Follow Z1R: Follow what is in the box Magical Sword Hearts on the Shops Tab.
10-14: Select a range from a drop down

### Randomize Letter
The letter joins the shuffled major items, and the letter cave offers whatever item lands there. No new logic rules.

### Allow Triforces in Stairways
Before the items are shuffled, each level's Triforce picks a spot among that level's major item spots: an item staircase, a major item's room, or its own room. It never leaves its level. The item it displaces takes the Triforce's old room, then the shuffle runs as usual under any Item Shuffle setting.

### Add L4 Sword
Off: no level-4 sword. 

Level 2: a new item staircase is added to level 2, holding one more sword upgrade. That sword joins the item shuffle, so it can end up anywhere. Collect all four sword upgrades, in any order, for a level-4 sword. 

*Needs generated dungeon shapes. 

Level 9: one more sword upgrade is added to level 9 as a floor item (a room item). Taken with the magical sword, it gives a level-4 sword. 

*Needs Progressive Items turned ON.

### Shuffle Wood Sword
The wood sword joins the shuffled major items, and its cave offers whatever item lands there (not Shuffle Wood Sword Cave, which moves the cave). A sword or the wand is always put in a cave you can walk into from the start: the wood sword cave, or the letter cave with Randomize Letter on when the wood sword cave's entrance is blocked.

### Shuffle Blue Potion

A blue potion joins the shuffled major items from the potion shop's middle slot, which sells any major item once in its place (never the letter, which opens the shop). 

The shop's own blue and red potions stay. 

*With a required item in the middle letter slot in the cave, the logic needs the letter to complete the seed.

### Four Potion Inventory
You can carry four potions instead of two.

### Magical Boomerang Does 1 HP Damage
The magical boomerang deals 1 HP of damage as well as stunning.

### Pegasus Boots
The boomerang becomes the Pegasus Boots and the magical boomerang the Magical Boots. 

With them on B, hold B and a direction to run: the Pegasus Boots charge for half a second, then run about a third faster than walking; the Magical Boots run about three quarters faster at once. 

Release B to walk. 

*The file saved after the ending holds the Magical Boots. 
*Needs Magical Boomerang Does 1 HP Damage off. 
*With a custom-sprite ROM, a custom sprite in the boomerang's tiles is replaced by the boot.

### Swap Swords and Rings
The White Sword and the Blue Ring trade places wherever they were placed, and so do the Magical Sword and the Red Ring: the White Sword is sold where the Blue Ring was, at its price, and the magical-sword cave offers the Red Ring for its hearts. 

Each cave keeps its heart requirement, and the hints name displays what was shuffled there. A pair with a starting item is not swapped. 

*Not with Swords: Wood Sword Only or Swordless.

### Swordlish
The wooden-sword cave gives its sword only to a player holding N triforce pieces (starting pieces count), and its old man says how many. 

The logic reaches the sword once N levels are won, or treats the white sword as the first sword. Swordlish removes the cave's extra candle (Extra Candles still adds the other one). 

Random picks one of five per seed: 
Normal, Wood Sword Only, No Wood Sword, Swordless or Swordlish. 

*Needs Swords: Normal.

### Swordlish pieces (min/max)
1-8 drop down selection 

### Offense Item Pacing

How soon the swords must come. The logic asks for a number of swords before it counts a dungeon's items, and counts sword items, not their tiers (the wooden sword is one). 
Earlier: 1 sword for levels 1 to 4, 2 from level 5. 
Normal: 1 sword from level 3, 2 from level 7. 
Later: 1 sword from level 5, 2 for level 9. 
Off asks for none. 
*Needs Swords:Normal

### Defense Item Pacing

How soon the rings must come. The logic asks for a number of rings before it counts a dungeon's items. 
Earlier: 1 ring from level 5, 2 for level 9. 
Normal: 1 ring from level 7. 
Later: 1 ring for level 9. 
Off asks for none. 
*The blue ring counts once its shop's door is reached.

## Locations
### Extra Raft Blocks

Six more cave screens near Westlake Mall and Casino Corner can only be reached by raft.

### Extra Power Bracelet Blocks

Seven more cave screens on West Death Mountain sit behind power-bracelet boulders.

### Randomize Lost Hills
The Lost Hills' path is new. The hint shop that sells the path in the original game sells the new one, for 1 rupee; the screens beyond the maze need it in the logic.

### Randomize Dead Woods
The Dead Woods' path is new. The hint shop that sells the path in the original game sells the new one, for 1 rupee; the screens beyond the maze need it in the logic. 
The maze now lets you out to the south, so Add Lost Woods Shortcut is automatically enabled with it, leading the way west towards the grave.

### Expanded Dungeon Locations
The nine dungeons are dealt onto 9 of 15 entrances: the first quest's nine and the second quest's six on other screens (2Q2, 2Q4, 2Q6, 2Q7, 2Q8 and 2Q9), so the recorder, raft, ladder or power bracelet may or may not be needed. 

Unchosen entrances stay closed or hold a cave; a shop on a chosen entrance moves to a free open cave. 

With Cave Shuffle: Dungeons Only this is Expanded Brackets, the other caves where they are; with All Caves, every other cave is shuffled too. 

*Needs Overworld Quest: 1st Quest or 2nd Quest.

### Do Not Segment Dungeons

### Level 9 Entrance: Triforces or Level-4 Sword

Triforce pieces: the NPC at level 9's entrance lets you in with the triforce pieces, as always. 

Level 4 sword: level 9 opens for a level-4 sword only; no triforce pieces are needed. 

*Needs Add L4 Sword set to Level 2; AND the wooden sword in its cave.

### Universal Drops v2.0 **beta**

Universal drops that keep the feel of the dungeons without them: each level holds as many bombs,rupees, and keys as with Allow Universal Drops In Shapes off, spread over all its rooms that can hold one. 

A room that can hold an item at its center puts it there half the time, and otherwise at a random one of its spots. 

Each level's three other item spots are drawn per seed, among squares you can reach from every door. 

*Shapes dungeons only; cannot be used with Allow Universal Drops In Shapes.

### Recorder Warping
The logic may ask you to reach a dungeon by playing the recorder instead of using the raft, where the dungeon's door stands on a screen only the raft reaches. 

*Greyed out, and does nothing, unless both Recorder to Unbeaten Dungeons and Recorder to New Dungeons are on.

## Enemies
### Recorder Kills Dungeon Pols Voice
In a dungeon, playing the recorder kills every Pols Voice in the room. 
*By Stratoform

### Like-Like Eats Rupees
A Like-Like drains rupees instead of eating the magical shield. 

*By gzip.

### Oops All Enemies
Every dungeon room's enemies come from one family, drawn room by room: Wizzrobes (red and blue), Keese (blue, red and dark) or Bouncers (Pols Voice and Vire). Rooms keep their enemy counts. Bosses, people, traps and Bubbles stay.

### Oops All Bosses
Dodongos: every boss room in levels 1 to 8 holds Dodongos, triple or single, wherever its layout allows them; the few rooms that cannot keep their own boss. Level 9 is unchanged.

### Harder Bosses

Digdogger and Manhandla move faster, Gohma fires more often, and Aquamentus fires more often and less regularly. 

Level 1 is a little harder, Level 3 much harder. 

The other bosses are unchanged, and no boss gains hit points or damage.

### Harder Ganon

Ganon heals slowly while the sword can hurt him, the time he stays visible after a hit varies, he may jump to another spot while the silver arrows can finish him, and Ganon's room shoots fireballs. 

Level 1 is a little harder, Level 3 much harder.

## Miscellaneous
### Speed Up Dungeon Transitions
No scroll delay between dungeon rooms. 
*By fiskbit.

### Speed Up Heart Fill
Fairies and potions refill hearts four times as fast. 
*By snarfblam

### Highlight No-Drop Rooms
In the dungeons, a room with blocks that can never hold an item draws its blocks in the level's other block color; every other room with blocks uses the usual one. No colors change, so in a level whose two block colors are the same the difference doesn't show. 

Rooms without blocks (water, the entrance) look as before. Does nothing with Allow Universal Drops In Shapes on.

### Disable Custom Music
For races: the Music setting offers only Off and Vanilla, so every racer plays with the game's own sound engine. 

*Randomized music changes how often the game lags a little, so it could give one racer an edge over another. It changes nothing in the seed itself.

### Start With Full Health
Loading a save file, and continuing or retrying after death, leaves every heart container full. 
*By ShadowOne333, kalita-kun and gzip.

### Compass Chime
With a level's compass, a chime plays when you enter a room that still holds an item you haven't collected: one that appears after a fight, or one down the room's stairway.

### Item Counter Field

The HUD's empty row under the rupees shows a chest, how many of the area's major items you have found, a second chest and the area's total: in a level, its rooms and item cellars, heart containers included whatever the item shuffle; on the overworld, the caves, the Armos and coast items and the shop wares in the item shuffle. Totals over 9 show in hexadecimal (A = 10). 
*By Ultralavos.



