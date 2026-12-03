# Day 3 - Foggy Forest

### Solve

```python
with open("input.txt", "r") as f:
    grid = [list(line.strip()) for line in f]

print(grid)

def part1():
    row = len(grid)
    col = len(grid[0])

    number_of_squares = 0

    for i in range(row):
        for j in range(col):
            for n in range(1, min(row - i, col - j)):

                if (grid[i][j] == '#' and
                    grid[i][j+n] == '#' and
                    grid[i+n][j] == '#' and
                    grid[i+n][j+n] == '#'):
                    number_of_squares += 1
                    n += 1

    print(number_of_squares)



def part2():
    pass

part1()
part2()
```



***

### Description



<mark style="color:$primary;">**Part 1**</mark>

The train comes to a stop in a large, misty forest. The Elves are here for _petrichor_, and they need the highest quality petrichor possible. The best petrichor comes from natural forests, but the Elves are having trouble remembering whether this part of the forest is <a href="https://en.wikipedia.org/wiki/Old-growth_forest" target="_blank">natural</a> or <a href="https://en.wikipedia.org/wiki/Tree_plantation" target="_blank">artificial</a>.

The local <a href="https://en.wikipedia.org/wiki/Afforestation" target="_blank">afforestation</a> protocols call for trees in artificial forests to be somewhat evenly spaced, causing them to sometimes appear in predictable arrangements. Even if the forest has been left unattended for a while, these predictable arrangements can sometimes still be detected.

That's where you come in. The Elves hand you a map of all of the trees in the area (your puzzle input).

The map is a grid where each position either contains a tree (`#`) or just ground (`.`). Your job is to count the number of times that four trees occur exactly at the four corners of a grid-aligned <a href="https://en.wikipedia.org/wiki/Square" target="_blank">square</a>.

For example, each of these small maps contains one square:

```
#...#
.....
.....
.....
#...#
```

```
.#..#
.....
.....
.#..#
.....
```

```
.....
.....
.##..
.##..
.....
```

```
#.###
.##.#
##.##
.#.#.
.##.#
```

These maps each contain two squares:

```
#..#
.##.
.##.
#..#
```

```
#...#
.....
..#.#
.....
#.#.#
```

```
#...#..
.......
..#...#
.......
#...#..
.......
..#...#
```

```
.##..
.##.#
.....
#.##.
..##.
```

This map contains _`5`_ squares (four small and one large):

```
#.#.#
.....
#.#.#
.....
#.#.#
```

This map contains _`30`_ squares:

```
#####
#####
#####
#####
#####
```

Analyze your map of all the trees in the area. _How many squares does the map contain?_



<mark style="color:$primary;">**Part 2**</mark>

As you're finishing your analysis, one of the Elves points out that the local afforestation protocols don't actually require that the trees be planted in a grid-aligned way. The resulting squares might be _rotated_!

Your job is once again to count squares, but now, you'll need to include squares at any rotation. For example, these maps each contain one square:

```
#...#
.....
.....
.....
#...#
```

```
.#...
....#
.....
#....
...#.
```

```
..#..
.....
#...#
.....
..#..
```

```
....#..
.......
#......
.......
......#
.......
..#....
```

These maps each contain _`6`_ squares (four small squares, a medium square, and a large square):

```
#..#..#
.......
.......
#..#..#
.......
.......
#..#..#
```

```
..#....
....#..
.#....#
...#...
#....#.
..#....
....#..
```

This map contains _`5`_ squares:

```
#.###
.##.#
##.##
.#.#.
.##.#
```

This map contains _`196`_ squares:

```
#######
#######
#######
#######
#######
#######
#######
```

Analyze your map again. Allowing for rotated squares, _how many squares does the map contain?_
