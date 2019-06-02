On each turn of the game, a bot has to place a piece that will be provided by the virtual machine.

To define a place where the piece has to be placed, my bot creates a heat map.

It is the map where each of the free cells at the map is represented by a number. This number is a distance between the current cell and the nearest enemy cell.

The distance is calculated with [Manhattan distance](https://en.wikipedia.org/wiki/Manhattan_distance):

For example, coordinates of the current cell — `A (i, j)`. Coordinates of the enemy cell — `B (x, y)`.

The formula is so simple:

```
distance = |i - x| + |j - y|
```

![Heat map](https://github.com/VBrazhnik/Filler/blob/master/images/heat_map.svg)

After heat map calculation, the bot tries to put the piece on each position of the map. But game rules have one restriction — the piece has to overlap one of the previously placed cells.

For possible places to put the piece, will be calculated a score — a sum of numbers on each position.

The place with the smallest score will be used to place the piece.

![Heat map with placed piece](https://github.com/VBrazhnik/Filler/blob/master/images/heat_map_piece.svg)

So created bot uses the following strategy — put the piece as close as possible to the enemy. Because its target is to surround the enemy to stop him.
