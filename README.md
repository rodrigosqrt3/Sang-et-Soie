# Le Sang et la Soie

A stealth game set in Paris in the winter of 1797, a few years after the Terror.

After the Terror, the families of the executed held the Bal des Victimes. You could only go in if a relative of yours had died on the scaffold, and the guests wore a red ribbon round the neck. Étienne de Vauclaire goes to it. He is an *Incroyable* in an emerald coat, and he has twenty-one nights to find Jacquet's page before the 20th of Frimaire.

![The Bal des Victimes](screenshots/bal.png)

## The game

Each night you leave the Bal and go into the city: the arcades and the wooden gallery of the Palais-Égalité, the old quarries under the Left Bank, the joiners' workshops of the Faubourg Saint-Antoine. Guards see and hear you. You can hide in crowds, in shadow and in the dark.

Étienne has a cane with a lead tip, so you can fight. The game keeps count of the guards you hurt. You can also avoid them.

Some obstacles are puzzles. You can put out street lamps to make a dark place, but a guard will usually come to see why the lamp went out. There is a strongroom gate held shut by a counterweight, and a message scratched on a pedestal that you need a cipher disc to read.

In conversations Étienne can answer in the Silk way (guarded, polite) or the Blood way (plain, direct). The people at the Bal notice which you use.

![The Palais-Égalité garden](screenshots/palais_garden.png)

## What is new in 0.2

- **A plan of Paris.** Press M. The first page is a plan in the style of the engravings of the 1790s: the Seine, its two islands, the wall of the Farmers-General, the districts of the game. A district colours itself as you enter its rooms. There are no arrows telling you where to go. Tab turns the page to the old map of rooms.
- **Finer pixels.** The whole city is redrawn with half the pixel size, and so are the people. The Bal is larger, with couples dancing, guests talking in pairs and a corner of armchairs. The Palais-Égalité has eight rooms, with stalls, tents, braziers and people of its own.
- **Passers-by answer.** Walk up to anyone in the street and press E. They stop, look at you and say something about the city. Some of it is gossip you can use.
- **A wardrobe.** Fifty-seven pieces of 1797 clothing: hats, coats, cravats, waistcoats, trousers, shoes. What you wear changes how each place sees you. The Palais, the Faubourg, the museums and the Bal each expect something different, and the police keep a description of what you wore.
- **Controls.** A gamepad works throughout, every key can be changed (Options, Controls), and the text can be made larger. Conversations keep a log of what was said. The game no longer prints the keys on screen; Étienne mentions them once, as he goes.
- **Sound.** Music, ambience and effects made for the game. They have not been tuned yet.

![The plan of Paris](screenshots/paris_plan.png)

![The wardrobe](screenshots/wardrobe.png)

![The Rue des Artisans](screenshots/faubourg.png)

![The Place de la Révolution](screenshots/place_revolution.png)

The city is drawn after Paris in 1797. Where the game departs from history, it does so on purpose (see *History* below).

## History

Real: the wooden gallery of the Palais-Royal (built in 1786), oil lanterns hung over narrow streets, the Faubourg Saint-Antoine with its joiners and cabinetmakers, the ossuary under the Left Bank (consecrated in 1786), the coup of 18 Fructidor and the military commissions that followed. In 1797 the bones in the quarries were still piled up unsorted. The walls of skulls and the sign over the door date from 1809, so they are not in the game.

Invented: the Vauclaire family, Gravelot, the book of names. The Bal des Victimes is probably a legend. In the game it takes place.

## How to play

1. Go to [Releases](../../releases) and download the latest `.zip`.
2. Unzip it and run `SangEtSoie.exe`.
3. Windows may warn that the publisher is unknown, because the game is not signed. Click *More info*, then *Run anyway*.

It runs on 64-bit Windows 10 and 11. The game saves automatically.

### Controls

These are the defaults. You can change every key in Options, Controls.

| Key | Gamepad | Action |
|---|---|---|
| WASD | Left stick | Move |
| Shift (hold) | LB (hold) | Creep |
| Space | B | Dash |
| Left click | X | Cane |
| Right click (hold) | LT (hold) | Le Regard: slows time, shows hidden marks |
| Q | RB | Throw a coin |
| E | A | Talk, read, take, use, put out lights |
| H / F | D-pad | Tonic / coffee essence |
| C / M | D-pad, Back | Notebook / plan of Paris |
| Esc | Start | Pause menu |

## Status

This is an early version. The whole story can be played from start to finish, from the prologue to the epilogue, with four endings. The sound has not been tuned, and some rooms are darker or plainer than they should be. To report a bug, open an [issue](../../issues).

## Credits

Made with [Godot Engine](https://godotengine.org) (MIT licence). The scenery is prepared with [Blender](https://www.blender.org) (GPL) and reduced to pixel art by scripts: no generated images are used.

Font: IM Fell English by Igino Marini, under the SIL Open Font License (see `FONT_LICENSE_OFL.txt`).

## Rights

© 2026 rodrigosqrt3. All rights reserved.

You can download the game and play it for free. You may not redistribute it, sell it, modify it, or reuse its story, characters, writing or art, in whole or in part, without written permission.

The source code is not public.
