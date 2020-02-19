**The Ditto Assumption Glitch** (aka the [Transform Assumption Glitch](https://glitchcity.info/wiki/Transform_assumption_glitch)) is a bug where the game assumes that if the pokemon caught was Transformed, that it was originally a Ditto. This was a fine assumption to make when they only had Ditto, the only pokemon to naturally learn Transform. However, this assumption fell apart when they added Mew, who learns Transform, or when they added Mirror Move, so the random bird your facing can also Transform.

[[Commit which fixes this glitch]](https://github.com/tustin2121/solidred/commit/a7131b477c19b68d67d9f7a1501dbfa8ff9c23ff)

The fix is simple: In `InitBattleCommon`, we store off the species of the opponent Pokemon. Then at the point of `ItemUseBall` when we're checking to see if the pokemon was transformed, we use this stored species instead of assuming it is Ditto.

Note that a requirement of this fix is to allocate a new variable to keeping the true form of the opponent pokemon for when the pokemon is caught. Here, we used an unused byte in wram for this purpose, which is all that's needed. You may need to use a different location if you've already used the spot we did.