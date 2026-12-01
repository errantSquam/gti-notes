# gti-notes
personal gates to infinity modding notes. using this repo to dump my notes if i ever want to return to gti in the future/compiling all the resources i've found

was in the middle of figuring out repacking but i don't think i can finish it in time </3

### starter editing

have to use skyeditor to edit actual pokemon selection (it is distributed in some lua scripts and code.bin as well)

moveset has to be edited in fixed_pokemon.bin 

gates starters starts at 08F0, file format is here: https://projectpokemon.org/home/docs/mystery-dungeon-3ds/fixed_pokemonbin-r18/

IDs here
- https://mysterydungeonwiki.com/wiki/Gates:List_of_Pok%C3%A9mon_by_ID
- https://mysterydungeonwiki.com/wiki/Gates:List_of_Moves

order is as follows:
```
Pikachu
Snivy
Tepig
Oshawott
Axew
```

### pokemon data editing
useful if you want to set a bird pokemon as your starter and don't want to see them flapping all over the place. 

for ducklett and rufflet, i used their post town IDs and then injected their regular stats/movepools/etc into the starters

at pokemon_data_info.bin, 
each entry is: E0 in size
So to get the pokemon entry, multiply pokemon by ID (see above) x E0

offsets are documented in 
- https://github.com/Blue587/gti_pokemon_data_randomizer/blob/main/gti_pokemon_data_info_randomizer.py (randomizer)
- https://blue587.github.io/PMD/GtI/pokemon_data_info_notes.txt 

example for my personal starter insertion, longer move IDs are in little endian

```
Ducklett (C0):
0x15a (5A 01)	Water Sport
0x37	Water Gun
0x1b0 (B0 01)	Defog
0xc4	Icy Wind (Tutor Move)

Rufflet (C2):
0x40	Peck
0x2b	Leer
0x1f	Fury Attack
0xf9	Rock Smash (Tutor Move)
```

More examples:
```
Ducklett starts at 5F60 until 6040, abilities are 3E 6A
Town!Ducklett starts at A800, abilities start at A8D8 which is 3E only, so e.g. need to patch in 6A

Rufflet starts at 7620 until 7700
Town!Rufflet starts at A9C0 until AAA0
```

## Portrait Editing

IMG file format
- image header: https://projectpokemon.org/home/forums/topic/33420-gates-to-infinity-from-img-file-to-png/
- image algo: https://projectpokemon.org/home/forums/topic/35921-pokemon-super-mystery-dungeon-and-pmdgti-research-and-utilities/page/5/

**working farc extractor (includes png support and such):**  https://github.com/ach4ndi/pkm_format_pmd_3ds_farc

*note that no executable is provided for the above so to build, need to download .net 4.0 and also add the Library/(dlls) under Project -> Properties -> Reference Paths

tutorials for installing legacy .net support:
 - https://stackoverflow.com/questions/74353631/download-net-framework-4-0-targeting-pack
 - https://www.c-sharpcorner.com/article/open-legacy-projects-4-5-framework-in-visual-studio-2022



