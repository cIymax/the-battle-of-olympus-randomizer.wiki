![](https://www.romhacking.net/hacks/nes/images/titles/8283titlescreen.png)
![](https://www.romhacking.net/hacks/nes/images/8283screenshot4.png)

## A. Legend
\* Included in base hack, Explorer Edition

\+ Available only in Development build

\@ Redisabled in favor of subsequent features

## B. Randomizer

Everything is done inside the rom.  No web app or program needed to randomize.  No need to repatch for a new randomization each time.

1. All items randomized.  Includes NPC items, enemy items, and background items
1. Manual and auto seeding
1. Can configure or even randomize your starting location for manual seeding (and auto seeding+)
1. Can configure the number of starting items in a range from zero to four
1. Can choose between ocarina and harp for three-item starts
1. Option for vanilla item locations+
1. Option for NPC rando with support for seeding+

## C. New Secrets
1. New weapon: fists of Argus.  May have been a dev weapon!
1. The lighting effect of the fist Argus has been moved to a new fire projectile for the fists, which allows the poor range of fist Argus to be improved.+  Hold A while executing the Argus to activate the fire projectile.
1. New harp warp in Argolis when you have 66 (or 660+) olives
1. "Konami codes" for starting near or at the end of game progression.  Great for attempting boss challenges!
1. Fist and sandal-less overrides for Konami codes+
1. Turbo option that increases player movement speed by 50%.+@ (redisabled for holding B to run)
1. Super option that increases player running jump height by 50% of base jump height without sandals.+  Does not affect standing jump height or walking jump height.
1. Player kill switch: hold Select while exiting the inventory menu.+  Great for speedrun attempts!

## D. Game Improvements
1. Seaway unblocked between Argolis and Phrygia.*  Creates new routing possibilities!
1. Harp routes rerouted to form a greater, singular loop.  It's between Phthia, Laconia, and Argolis.
1. Argus beam range extended by the number of fragments of love you have collected, for a max added range of 200%.+
1. Faster walking on stairs+
1. Jumping off stairs+
1. The cutscene preceding the title screen has been skipped+
1. Nerfed Tartarus City's upside-down gap jump's forced flip point+
1. Olive-carrying capacity expanded from 99 to 990.+
1. Tartarus troll door nerfed+@ (redisabled for NPC rando)
1. Drops disappear after two seconds+
1. Enemies respawn automatically+
1. Cerberus stays dead+@ (redisabled for NPC rando)
1. Hold B to Run+ (replaces Turbo option)
1. Enter the hidden door in Argolis without needing the Eye of Graeae to reach the hidden shore+
1. Get your stolen item back from Ares+
1. Supports Retro Achievements ([info](https://github.com/cIymax/the-battle-of-olympus-randomizer/wiki#f-retro-achievements)).

## E. Game Rebalancing
1. Olive pickup rate increased to 16x* (10x with increased carrying capacity+—see above)
1. Salamander-skin pickup rate* (or drop rate+) increased to 4x
1. Tartarus available from game start.*  Great for low% challenge runs!
1. Quick start starts you at Zeus's Temple by default, with three starting items including Ocarina
1. Softlock potential has been eliminated by making certain bosses vulnerable to wooden weapons
1. Weapon damage range expanded so wooden weapons can do weaker damage to bosses than staff
1. Teo giant snakes repositioned in Phrygia to enable Fist runs through Phrygia
1. Sword Argus no longer depletes player health+
1. Overfarming protection removed, so drop rates will not be reduced no matter how much you farm in the same area+
1. Removes blocking of enemy respawns, by making olive and bay-leaf drops automatically disappear after two seconds have passed+
1. Salamander-skin drop rate increased to 4x while pickup rate reduced to 1x+
1. Player projectile speed doubled+

## F. Technical
1. Rom size doubled from 128 KB to 256 KB

## G. Known Issues
1. Password system has been repurposed for manual seed entry.  So the password system is no longer present.  The password system would have needed to be overhauled anyway to accommodate hack state.
1. Enemy items and background items may not show the correct sprite.  This is due to limitations in the way the vanilla game stores game data in the different rom banks.
1. No sound effect or graphical effect in inventory screen when reequipping the fists of Argus
1. Starting in Tartarus requires you to enter and exit the nearby NPC door to allow the outer area to scroll
1. The Salamander Shield has been replaced with a Golden Athena's Shield in terms of drops.+  This is an intentional tradeoff to allow for the Golden Apple drop to be displayed given the limitations of the vanilla game.
1. The Release build has a bug that shows you a Prometheus clone if you take a death in Argolis after a Harp warp.  This has been fixed in the Development build.+
1. Staff fireballs have double the range due to the speed increase.+