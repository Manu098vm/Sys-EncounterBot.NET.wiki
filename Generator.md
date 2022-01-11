The Generator basically do what PokéFinder do, but slower. 
This routine can still be useful if you're lazy and you don't want to copy/paste states into external programs, or if you want to calculate **wild encounter slots** reading the pg location directly from ram. 
Seriously, if you're not lazy as I am, just use PokeFinder.

## Game Setup
If you want to calculate proper encounter slots for wild encounters, stand in the route your target will be.

For any other calculation, just encure that your console is up and running the game.

## Bot Setup
Download or compile the latest Sys-EncounterBot.

Go in the Hub tab and select `Generator` under `BDSP_RNG->Routine`, then open the `GeneratorSettings`.

If you're seeking for specific target calculation, leave `GeneratorVerbose` to false, and set `GeneratorMaxResults` as the max advances you're available to wait to hit your target.
Otherwise, if you just wanna check which Pokémon the next few frames will generate, set `GeneratorVerbose` to true. This will make the routine slower due to logging.


Scroll down and set `RNGType`, `CheckMode`, `WildMode` and `Event` according to your target.

The settings should be self-explainatory, but here's some examples.
If you want to RNG a Pokémon from a Grass, or a Grotto encounter use the settings as follows.

![img1](https://imgur.com/a/FrHN2NN)


Go back to the Bots tab, select `LGPE_OverworldScan`, click `Add` then `Start All`.

## Unfreeze
The Shiny Check routine works locally in your switch (thanks Zaksabeast!), if `OnlyShiny` is set to true. If the EncounterBot executable will crash, or if it will be closed unexpectedly, the routine will still run in the console background. This means that if a shiny is found, the game will freeze. 
If this happens, select `TestRoutine` under `LGPE_OverworldScan` and select `Unfreeze` under `TestRoutine`. Go back to the Bots tab, select `LGPE_OverworldScan`, click `Add` then `Start All`. The game will unfreeze and you can catch the shiny appeared, if you wish to.
Rebooting the game will also work to remove the ShinyCheck routine, but you will lose the shiny this way.