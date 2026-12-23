# My Golem

**[Play it in your browser](https://huckleberryhamilton.github.io/MyGolem/)** · [More games](https://huckleberryhamilton.github.io/#mygolem)

A low-poly 3D smash-'em-up for phones. You are the sorcerer in the saddle of a golem: walk it into town after town and flatten them before the townsfolk break it apart. Played one-handed, in portrait.

## How it plays

- **Drag anywhere to walk.** Push into houses and the golem smashes on its own. Stomp hits everything around you, Hurl throws a chunk of your golem at anything far away, and your wand pecks at the nearest foe by itself.
- **Size matters.** Anything below the golem's waist gets trampled, chest-high things break when you barge them (and chip you), and taller ones need smashing or a Stomp.
- **March down the king's road.** A run is twelve towns long and ends at the capital, Kingsreach. After each town you pick your next one from two or three roads, and every kind of town (market, mill, timber, forge, quarry, barrow, garrison) has its own layout and its own materials. Flatten Kingsreach for an ending that depends on what your golem is made of, then march on past the crown if you like.
- **Rebuild as you go.** Stand near a fountain, well, rubble, a tree, a forge, a quarry or a barrow and Summon to rebuild. Tap a limb first to aim it.
- **The town fights back.** Pitchforks, archers, fire arrows, catapults, cannons and ballistae, while builder crews fortify the far side of town. Topple the bell tower to quiet the alarm.
- **Heroes and bosses.** Named heroes smash some materials and bounce off others, and some flee and return with a grudge. Giants and dragons come to wreck the town, so you have to save it before you can destroy it.

## Materials

Each limb takes the shape of the material it is mostly made of. Mix two in one limb, about a quarter each, for an alloy.

| Material | Look | Plays like |
|---|---|---|
| Stone | Fitted masonry with arches | Tough; cracks, then a whole section drops |
| Water | One smooth, flowing body | Fireproof; leaves puddles that slow foes and douse fires |
| Wood | Rope-bound logs and trailing branches | Fast; a burning wooden limb spreads fire |
| Iron | Riveted plates and pistons | Slow, huge hits; glows hot near fire and sets things alight |
| Rubble | A tumbling cluster with a trailing tail | Punches spray shrapnel; pulls debris back in near ruins |
| Bone | Ribs, claws and spikes | Longer reach; scares townsfolk |
| Scale | Overlapping dragon scales | Fireproof; deflects arrows and bolts |

Stone comes from quarry towns. Bone comes from barrow towns and the giants you drive off, and scale from dragons.

## Also in it

- Six alloys to discover, recorded in the Grimoire
- A boon after every town, and hero crystals that boost your damage for the whole run
- Timed contracts, chair upgrades and new spells as you raze more
- A Daily Town that everyone gets the same, three daily challenges, and robes to unlock

## Running it

It is a single HTML file, `index.html`, with no build step. It loads three.js (r128) from cdnjs, so it needs an internet connection. Keyboard also works: WASD or arrows to walk, Space smash, F stomp, E summon, H hurl, Q essence, R greater summon.

For testing on the title screen, add `#look-stone`, `#look-water`, `#look-wood`, `#look-iron`, `#look-rubble`, `#look-bone`, `#look-scale` or `#look-mix` to the address to dress the golem in that material. Add `-front` (for example `#look-scale-front`) to face it.
