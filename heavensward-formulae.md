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
    levelFactor += 0.050504* min(lDiff,5)
if lDiff > 5:
    levelFactor += 0.020336 * min(lDiff - 5, 10)
if lDiff > 15:
    levelFactor += 0.010312* min(lDiff - 15, 5)
if lDiff > 20:
    levelFactor += 6.6386e-04 * min(lDiff - 20, 100)

levelAdjustedBaseProg = (1 + levelFactor) * baseProg
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes below Crafter Level
```
# Everything you know is wrong. :(
```

### Effect of Level on Progress for Higher Level Recipes
```python
# Level difference penalty appears to be capped at -6 for now
levelFactor = 0
if lDiff < 0: 
    levelFactor += 0.080554 * max(lDiff, -5)
if lDiff < -5:
    levelFactor += 0.04879 * max(lDiff - (-5), -1)    

levelAdjustedBaseProg = (1 + levelFactor) * baseProg
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes above Crafter Level
```python
if Ingenuity1 == True && lDiff == -6:
    lDiff = -3
```

### Effect of Control on Quality
```python
baseQualityIncr = -3.20558E-11 * control^4 + 1.01831E-07 * control^3 + ...
        - 7.88982E-05 * control^2 + 0.388501 * control + 24.8549 
```

### Effect of Recipe Level on Quality for Even Level Recipes
Higher level recipes produce lower quality gains for same effective control and multipliers.
It is not related to the difference between crafter and recipe level as evidenced by:

Recipe                         | CLvl | RLvl | Control | IQStacks| AMult| CMult| Inno| GS | ActQ| Ing1| Ing2| Difficulty 
------------------------------ |----|----|-----|---|---|---|---|---|-----|---|---|----  
Titanium Cross Pein Hammer_291 | 55 | 55 | 470 | 1 | 1 | 1 | 0 | 0 | 198 | 0 | 0 | 697 
Dhalmel Leather_222            | 54 | 54 | 470 | 1 | 1 | 1 | 0 | 0 | 199 | 0 | 0 | 320

### Effect of Level Difference on Quality for Lower Level Recipes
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