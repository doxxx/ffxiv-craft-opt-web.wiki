# Heavensward Crafting Formulae

## Crafter and Recipe Levels

Crafter and recipe levels for the new recipes appear to be based on the table found in the [Desynthesis Leveling and Endgame Guide](http://forum.square-enix.com/ffxiv/threads/181498-Desynthesis-Endgame-Guide) thread. Replicated here for convenience.

Level         | Effective Level 
------------- | ----------------
51            | 115/120<sup>*</sup>         
52            | 125             
53            | 130             
54            | 133             
55            | 136             
56            | 139             
57            | 142             
58            | 145             
59            | 148             
60            | 150             

<sup>*</sup>115 for recipes with 169 or 339 difficulty. 120 for everything else.

## Crafter Level 51+
**All formulae apply strictly to crafter levels 51+. No attempt has been made to round coefficients. Everything subject to more data becoming available.**

### Effect of Craftsmanship on Progress
```python
baseProg = 0.217259 * craftsmanship - 2.28045
```
### Effect of Level on Progress for Lower Level Recipes
```python
levelFactor = 0
if lDiff > 0: 
    levelFactor += 0.0507467 * min(lDiff,5)
if lDiff > 5:
    levelFactor += 0.0204540 * min(lDiff - 5, 10)
if lDiff > 15:
    levelFactor += 0.0110203 * min(lDiff - 15, 5)
if lDiff > 20:
    levelFactor += 6.80907e-04 * min(lDiff - 20, 100)

levelAdjustedBaseProg = (1 + levelFactor) * baseProg
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes below Crafter Level
```python
# Work in progress
lDiff = cLvl - rLvl
lDiff = lDiff + 14    # Ingenuity
lDiff = lDiff + 16    # Ingenuity II
```

### Effect of Level on Progress for Higher Level Recipes
```python
# Level difference penalty appears to be capped at -6 for now
levelFactor = 0
if lDiff < 0: 
    levelFactor += 0.0811687 * max(lDiff, -5)
if lDiff < -5:
    levelFactor += 0.0439305 * max(lDiff - (-5), -1)    

levelAdjustedBaseProg = (1 + levelFactor) * baseProg
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes above Crafter Level
```
Work in progress...
```

### Effect of Control on Quality
```python
baseQualityIncr = -3.20558E-11 * control^4 + 1.01831E-07 * control^3 + ...
        - 7.88982E-05 * control^2 + 0.388501 * control + 24.8549 
```

### Effect of Level on Quality for Lower Level Recipes
No effect of `lDiff` on quality for lower level recipes

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes below Crafter Level for Quality
No effect of `lDiff` on quality for lower level recipes

### Effect of Level on Quality for Higher Level Recipes
```python
levelFactor = 0.0413062
levelAdjustedBaseQualityIncr = (1 + levelFactor) * baseQualityIncr 
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes above Crafter Level for Quality
Both Ingenuity and Ingenuity 2 seem to remove the effect of the level penalty entirely.

## Other Remarks
* Name of Element + Brand of Element is `3.00 * LevelAdjustedBaseProgress` when progress is 0.
* Muscle Memory is `0.33 * Difficulty`, not `Difficulty/3`.