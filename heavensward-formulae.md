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
baseProg = 0.212514 * craftsmanship + 0
```
### Effect of Level on Progress for Lower Level Recipes
```python
levelFactor = 0
if lDiff > 0: 
    levelFactor += 0.049782 * min(lDiff,5)
if lDiff > 5:
    levelFactor += 0.020684 * min(lDiff - 5, 10)
if lDiff > 15:
    levelFactor += 0.009599 * min(lDiff - 15, 5)
if lDiff > 20:
    levelFactor += 0.000724 * min(lDiff - 20, 100)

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
```
Work in progress...
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes above Crafter Level
```
Work in progress...
```

### Effect of Control on Quality
```
Work in progress...
```

### Effect of Level on Quality for Lower Level Recipes
```
Work in progress... Probably zero... Probably... >_>
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes below Crafter Level for Quality
```
Work in progress...
```

### Effect of Level on Quality for Higher Level Recipes
```
Work in progress...
```

### Effect of Ingenuity and Ingenuity II on Level Difference for Recipes above Crafter Level for Quality
```
Work in progress...
```
