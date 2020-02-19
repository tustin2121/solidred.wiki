### The Bug
```asm
; determine if wild pokemon can appear in the half-block we're standing in
; is the bottom right tile (9,9) of the half-block we're standing in a grass/water tile?
    coord hl, 9, 9
    ld c, [hl]
    ld a, [wGrassTile]
    cp c
    ld a, [wGrassRate]
    jr z, .CanEncounter
    ld a, $14 ; in all tilesets with a water tile, this is its id
    cp c
    ld a, [wWaterRate]
    jr z, .CanEncounter
```
```asm
.gotEncounterSlot
; determine which wild pokemon (grass or water) can appear in the half-block we're standing in
    ld c, [hl]
    ld hl, wGrassMons
    aCoord 8, 9
    cp $14 ; is the bottom left tile (8,9) of the half-block we're standing in a water tile?
    jr nz, .gotWildEncounterType ; else, it's treated as a grass tile by default
    ld hl, wWaterMons
; since the bottom right tile of a "left shore" half-block is $14 but the bottom left tile is not,
; "left shore" half-blocks (such as the one in the east coast of Cinnabar) load grass encounters.
```

Notice that the top `coord` command checks tile (9,9), the bottom right tile, to determine if there should be an encounter. Notice that the bottom `aCoord` command checks tile (8,9), the bottom left tile, to determine what kind of encounter we should get.

This discrepancy is what causes the Cinnabar Coastline to harbor glitch mons, as the bottom right tile provides the water encounter rate, while the bottom left tile provides the (non-existent) grass encounter table. This discrepancy is also why there are certain tiles in Viridian Forest which cannot give encounters, because the bottom right flower tile is not an encounter tile.

### The Fix

[[Commit which fixes this glitch]](https://github.com/tustin2121/solidred/commit/dd24eeb13d16490d47cedc9d119bb007939d1715)

If both of those check the bottom left tile (9,9), there would be water Pokemon on the Cinnabar Coastline, and the flower tiles remain encounter-less in Viridian Forest.

If both of those check the bottom right tile (8,9), there would be no encounters along the Cinnabar Coastline, and encounters would spawn on flower tiles in Viridian Forest. We went with this solution.

This change fixes the source of several categorized glitches:
* The Old Man Glitch [[B]](https://bulbapedia.bulbagarden.net/wiki/Old_man_glitch) (the Old Man still stores his name in the grass encounter table, but it doesn't get referenced anywhere where it shouldn't)
* The ability to fight Safari Zone pokemon outside the Safari Zone [[B]](https://bulbapedia.bulbagarden.net/wiki/Fight_Safari_Zone_Pok%C3%A9mon_trick)
* The encounterless tiles in Viridian Forest, as mentioned above.

(Thanks to [m4-used-rollout](https://github.com/m4-used-rollout) for this explanation and fix)
