# Goal Building
> Static grid with array of heights of blocks on given tile for example simple pyramid in the middle:
```
0 0 0 0 0 0 0
0 0 0 1 0 0 0
0 0 1 2 1 0 0
0 1 2 3 2 1 0
0 0 1 2 1 0 0
0 0 0 1 0 0 0
0 0 0 0 0 0 0
```

# Building Grid
> This is the grid where robots are moving, and where given goal building needs to be constructed by them.

> If robots will work on separate threads then grid needs to be synchronized for them

> Initialized with height and width and integer array of that size

> Has two sided dictionary of objects and their indexes starting from 1 that have corresponding values somewhere on grid.

> Example:
```
1 <=> block with size 1
2 <=> block with size 2
3 <=> block with size 3
4 <=> source
5 <=> ramp left
6 <=> ramp up
7 <=> ramp right
8 <=> ramp down
9 <=> robot 1

4 0 0 0 0 0 0
0 0 0 1 0 0 0
0 7 1 1 1 0 0
0 0 1 2 1 0 0
0 0 1 1 9(1) 5 0
0 0 6 0 0 0 0
0 0 0 0 0 0 4
```

TODO: 
realized that robots need to be on separated layer and even thought this is real grid of map, each robot needs to have its own map


