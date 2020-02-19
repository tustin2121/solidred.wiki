**The Ghost Marowak Skip** (as documented [[here]](https://glitchcity.info/wiki/Go_past_the_Marowak_ghost_without_a_Silph_Scope)) is the ability to use either Teleport or a PokeDoll to escape battle with the ghostly Marowak at the top of the Pokemon Tower, and to have the game count this as a win and the ghost disappears. This eliminates the need to go to the Celadon Rocket Hideout and obtain the Silph Scope ([easily knocking a half-hour or so off your speedrun](https://www.reddit.com/r/speedrun/comments/47qpzs/pokemon_community_has_changed_the_rules_and/d0f6icw/?context=1) and [causing massive controversy in the speedrunning community](https://www.reddit.com/r/speedrun/comments/47qpzs/pokemon_community_has_changed_the_rules_and/d0faa4e/?context=10) and [a subsequent splitting of categories and reshuffling of rules](https://www.speedrun.com/pkmnredblue#Any_Glitchless_Classic)).

### The Bug
There is a variable named `wBattleResult`, which holds the result of the most recent battle for use by scripts and other things. When it is 0, the battle was lost. When it is 1, the battle was won. When it is 2, the battle was ended by running away.

When a battle begins, `wBattleResult` is set to 1. When the last opponent Pokemon is fainted, it is set to 1. When the player runs from battle using the Run command, it is set to 2.

But due to an oversight, the variable is not set when a PokeDoll or the move Teleport is used to end the battle. Therefore the game defaults to assuming you won the battle instead of enforcing running away. For most wild battles, this doesn't matter. But the Marowak Ghost specifically is looking for you to defeat the wild Marowak to continue (and in order for you to even touch it, you need the Silph Scope). If you run by normal means, the battle doesn't go away, simply resets.

### The Fix
[[Commit which fixes this skip]](https://github.com/tustin2121/solidred/commit/ceffb7f38668387d14d4eb4b3a87488d37942467)

A proper fix would be to ensure the PokeDoll and Teleport battle endings set `wBattleResult` as well. But that's not necessary because nothing touches `wBattleResult` during battle unless an explicit end of the battle is coming up. So we can simply initialize `wBattleResult` to 2 (ran from battle) at the start of battle. This is a simple fix which works, but may not be properly sufficient if you're overhauling the battle system for some reason.

(Thanks to [m4-used-rollout](https://github.com/m4-used-rollout) for this explanation and fix)