# Le Sang et la Soie

Le Sang et la Soie is a stealth and deduction game set in Paris in the winter of 1797. It is drawn in the style of the hand-coloured engravings of that time.

You play Étienne de Vauclaire, whose father was guillotined during the Terror. He goes to the Bal des Victimes, a ball for people who lost a relative that way, where the guests wear a red ribbon round the neck. One night a man dies on the stairs of the ball. He is carrying a note signed by Étienne's brother, who has been missing for three years, and Étienne starts to look for him.

![Title screen](screenshots/title.jpg)

## The game

Each night starts at the Bal. From there you go out into the city: the Palais-Égalité, the Louvre while it was being turned into a museum, the old quarries under the Left Bank and the workshops of the Faubourg Saint-Antoine.

What Étienne hears from people and finds in the rooms is written down in his notebook. When you put together two notes that are related, he draws a conclusion from them, and this is how you find out where to go next. If you get stuck, there is a setting that helps with finding the way.

Guards can see and hear you. The red area in front of a guard shows what he can see. You can stay in the dark, stand still among other people, put out lamps, throw a coin to distract a guard, change clothes, or sit on a bench with a newspaper until he has passed. Étienne also carries a cane and can fight. The game keeps track of the people you hurt.

In conversations, some answers are polite and guarded and others are plain and direct. The game calls them Silk and Blood. The other characters treat Étienne differently depending on the answers you give.

![The Bal des Victimes](screenshots/bal.jpg)

![The garden of the Palais-Égalité](screenshots/palais_garden.jpg)

## Changes in version 0.3

- All the graphics were redone. Versions 0.1 and 0.2 used pixel art. Rooms, characters and menus are now drawn with ink lines, hatching and watercolour, based on prints from the 1790s. The Bal is the first room fully painted in watercolour, and I plan to do the same with other rooms.
- The game uses the whole screen on monitors of any shape.
- During conversations the two characters are shown large, and Étienne wears the clothes you chose for him.
- Health, stamina and money are only shown when they change.
- The notebook collects what you hear and see, and you can combine the notes in it.
- People in the streets sit down, read the papers, buy from the stalls and argue. Guards sometimes ask strangers for their papers.
- There are six shops: two that sell medicine, one for old clothes, a smuggler, a woman who trades in government bonds, and a pawnbroker.
- There are new puzzles, which use printing type, a folding screen, the optical telegraph, the numbered pillars in the quarries and a child's drawings.
- All the dialogue was rewritten.
- Doors, fires, footsteps and voices have sounds. The music no longer starts again after a few seconds.
- If you close the game in the middle of a night, it continues from the last door you went through.
- Fixed: Étienne or a guard could disappear during a fight, and the game could not be finished after that.
- New options: text size, picture size, lighter hatching, less screen shake, slower guards, hold or press to creep, and separate volumes for music and background sounds.

![A conversation](screenshots/talk.jpg)

![The notebook](screenshots/notebook.jpg)

![The Rue des Artisans](screenshots/faubourg.jpg)

![The salon](screenshots/salon.jpg)

![The map of Paris](screenshots/paris_plan.jpg)

## History

The places were drawn from prints and maps of the time, and some of what people say in the street comes from police reports of 1797. The wooden gallery of the Palais-Royal, the joiners of the Faubourg Saint-Antoine, the money dealers, the optical telegraph on the roof of the Louvre, the numbered pillars in the quarries and the coup of 18 Fructidor are all historical. The walls of skulls in the catacombs were built from 1809 on, so the game shows the bones in unsorted piles, as they were in 1797.

The Vauclaire family, Gravelot and the list of names are invented. Historians are not sure that the Bal des Victimes really took place, and it may be a legend.

## How to play

1. Go to [Releases](../../releases) and download the latest `.zip`.
2. Unzip it and run `SangEtSoie.exe`.
3. Windows may warn that the publisher is unknown, because the game is not signed. Click *More info*, then *Run anyway*.

It runs on 64-bit Windows 10 and 11. The game saves by itself.

**Content:** violence with a cane, sabres and a pistol, some blood, a dead body, human bones, mentions of the guillotine, alcohol, laudanum (an opiate), a gaming house and a lottery ticket. There is no gambling with real money. The game works offline, has no purchases and does not collect data.

### Controls

These are the defaults. You can change every key, and every button of the gamepad, in Options.

| Key | Gamepad | Action |
|---|---|---|
| WASD | Left stick | Move |
| Shift (hold) | LB (hold) | Creep |
| Space | B | Dash |
| Left click | X | Cane |
| Right click (hold) | LT (hold) | Le Regard: slows time, shows hidden marks |
| Q | RB | Throw a coin |
| E | A | Talk, read, take, use, sit down, put out lights |
| R | Y | Change mask |
| H / F / G | D-pad up, D-pad left, RT | Drink a tonic / take coffee drops / break a vial |
| C / M | D-pad down, Back | Notebook / plan of Paris |
| Esc | Start | Pause menu |
| F11 | | Window or full screen |

## Status

This is an early version. The story can be played from beginning to end and has four endings, but I am still working on it and it will probably change in later versions. To report a bug, open an [issue](../../issues).

## Credits

Made with [Godot Engine](https://godotengine.org) (MIT licence). The scenery was modelled in [Blender](https://www.blender.org) and turned into drawings by scripts. The characters are drawn by the game while it runs. No image generator was used.

Typefaces: IM Fell English by Igino Marini, Cormorant SC and Libre Baskerville by their project authors, all under the SIL Open Font License (see `FONT_LICENSE_OFL.txt`). The paintings in the museum rooms and the plan of Paris come from reproductions in the public domain.

## Rights

© 2026 rodrigosqrt3. All rights reserved.

You can download the game and play it for free. You may not redistribute it, sell it, modify it, or reuse its story, characters, writing or art, in whole or in part, without written permission.

The source code is not public.
