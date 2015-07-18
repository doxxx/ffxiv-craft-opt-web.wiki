# Heavensward Crafting Formulae

**All formulae apply strictly to crafter levels 51+. No attempt has been made to round coefficients. Everything subject to more data becoming available.**

## Effect of Craftsmanship on Progress
```python
baseProg = 0.212514 * craftsmanship + 0.000445
```
## Effect of Level on Progress for Lower Level Recipes

```python
levelFactor = 0
if lDiff > 0: 
    levelFactor += 0.050502 * min(lDiff,5)
if lDiff > 5:
    levelFactor += 0.020542 * min(lDiff - 5, 10)
if lDiff > 15:
    levelFactor += 0.004858 * min(lDiff - 15, 10)
if lDiff > 25:
    levelFactor += 0.000853 * min(lDiff - 25, 75)

levelAdjustedBaseProg = (1 + levelFactor) * baseProg
```

## Effect of Ingenuity and IngenuityII on Level Difference for Recipes below Crafter Level
```python
lDiff = cLvl - rLvl
lDiff = lDiff + 17    # Ingenuity
lDiff = lDiff + 20    # IngenuityII
```