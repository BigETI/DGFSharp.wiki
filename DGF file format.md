# DGF file format

This documentation was created from reverse engineering DGF files, which are garden files used by [Daisy's Garden 2](http://www.ib-burkart.de/games.htm#Games_DaisysGarten).

## Header (4 bytes)

```
[0x01, 0x67, 0x07, 0x04]
```

```
0x04076701
```

## Game name (Number of characters + 1 bytes)

1. Game name length (1 byte)
2. Game name (Game name length bytes)

```
"FB: Daisy's Garden 2"
```

## Unknown (3 bytes)

```
[0x07, 0x00, 0x00]
```

```
0x000007
```

## Encrypted edit password (Number of characters + 1 bytes)

1. Encrypted edit password length (1 byte)
2. Encrypted edit password (Encrypted edit password length bytes)

## Encrypted play password (Number of characters + 1 bytes)

1. Encrypted play password length (1 byte)
2. Encrypted play password (Encrypted play password length bytes)

## Encrypted apply play password until garden number (Number of characters + 1 bytes)

A number string is encrypted with the same algorithm passwords are encrypted.

1. Encrypted apply play password until garden number length (1 byte)
2. Encrypted apply play password until garden number (Encrypted apply play password until garden number length)

## Author name (Number of characters + 1 bytes)

1. Author name length (1 byte)
2. Author name (Author name length bytes)

## Comments (Number of characters + 1 bytes)

1. Comments length (1 byte)
2. Comments (Comments length bytes)

## Garden 1 MIDI path (Number of characters + 1 bytes)

1. Garden 1 MIDI path length (1 byte)
2. Garden 1 MIDI path (Garden 1 MIDI path length bytes)

## Number of garden (2 bytes)

## Unknown constant (1 or 6 bytes)

```
0x00:			Version 1 (1 byte)
0x00090001FFFF:	Version 2 (6 bytes)
```

## Internal header (9 bytes)

```
[0x43, 0x44, 0x61, 0x69, 0x73, 0x79, 0x67, 0x50, 0x67]
```

```
"CDaisygPg"
```

## Program version (2 bytes)

```
0x0001:	Version 1
0x0002:	Version 2
```

## Garden (see garden)

---

# Garden

## Garden name (Number of characters + 1 bytes)

1. Level name length (1 byte)
2. Level name (Level name length bytes)

## Garden MIDI path (Number of characters + 1 bytes)

1. Garden MIDI path length (1 byte)
2. Garden MIDI path (Garden MIDI path length bytes)

## Garden width (2 bytes)

## Garden height (2 bytes)

## Garden time (2 bytes)

## Garden grid cell count (4 bytes)

The stored value is just level width * level height

## Cells (Level grid cell count * 3 bytes)

## Number of entities (4 bytes)

## Entities (see entities)

## Garden separator (4 bytes)

Last entry does not have this constant

```
0x00028001
```

---

# Cell

## Block ID (1 byte)

```
0x01:	Air
0x02:	Ground
0x03:	Climbable
0x04:	Door
0x05:	Water
```

## Block variant (2 bytes)

### Air

```
0x0000:	Nothing
0x0001:	Fence
0x0002:	Bush
0x0003:	Left cloud
0x0004:	Right cloud
0x0005:	Sun
0x0006:	Left arrow
0x0007:	Right arrow
0x0008:	Up arrow
0x0009:	Down arrow
```

### Ground

```
0x0000:	Default
0x0001:	Trap
0x0002:	Hard ground
0x000D:	Grass ground
0x000E:	Trap with grass
0x000F:	Hard ground with grass
0x001A:	Mole hill
```

### Climbable

```
0x0000:	Ladder
0x0001:	Ladder showing up when finished
0x0003:	Rope
0x0004:	Ladder vanishing when finished
```

### Door

```
0x0000: Red door
0x0001: Yellow door
0x0002: Green door
0x0006: Automatically closing red door
0x0007: Automatically closing yellow door
0x0008: Automatically closing green door
```

### Water

```
0x0000:	Full
0x0001:	Surface
```

---

# Entity

## Entity ID (1 bytes)

```
0x01:	Daisy
0x02:	Mole
0x03:	Worm
0x04:	Lift
0x05:	Key
0x06:	Fruit
0x07:	Vegetable
0x08:	Flower
0x09:	Question mark
```

## Entity variant (2 bytes)

### Daisy

```
0x0000:	Default
```

### Marmot

```
0x0000:	Default
```

### Worm

```
0x0000:	Right moving worm
0x0001:	Left moving worm
```

### Lift

```
0x0000:	Up moving lift
0x0001:	Down moving lift
0x0002:	Left moving lift
0x0003:	Right moving lift
```

### Key

```
0x0000: Red key
0x0001: Yellow key
0x0002: Green key
```

### Fruit

```
0x0000: Apple
0x0005: Lemon
0x0006: Cherry
0x0007: Pineapple
```

### Vegetable

```
0x0000: Garlic
0x0001: Mushroom
0x0002: Spinach
0x0003: Carrot
```

### Flower

```
0x0000: Sunflower
0x0004: Tulip
0x0005: Yellow daisy
0x0006: Rose
```

## X position (2 bytes)

## Y position (2 bytes)

## Extra

### Daisy (0 bytes)

### Marmot (8 bytes)

Parameters with -1 mean they are infinite in size

1. Left bounds (2 bytes)
2. Top bounds (2 bytes)
3. Right bounds (2 bytes)
4. Bottom bounds (2 bytes)

### Worm (8 bytes)

Parameters with -1 mean they are infinite in size

1. Left bounds (2 bytes)
2. Top bounds (2 bytes)
3. Right bounds (2 bytes)
4. Bottom bounds (2 bytes)

### Lift (8 bytes)

Parameters with -1 mean they are infinite in size

1. Left bounds (2 bytes)
2. Top bounds (2 bytes)
3. Right bounds (2 bytes)
4. Bottom bounds (2 bytes)

### Key (0 bytes)

### Fruit (0 bytes)

### Vegetable (0 bytes)

### Flower (0 bytes)

### Question mark (Number of characters + 1 bytes)

1. Tip text length (1 byte)
2. Tip text (Tip text length bytes)