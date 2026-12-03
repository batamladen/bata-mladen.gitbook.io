# Day 2 - Fulminating Farmland

### Solve

```python
with open("input.txt", "r") as f:
    input = f.read().strip()


def part1():
    waypoints = "roygbv" * 1000
    start_position = 0
    distance_traveled = 0

    for i in input:
        for j in range(start_position + 1, len(waypoints)):
            if i == waypoints[j]:
                distance_traveled += abs(j - start_position)
                start_position = j
                break

    print("Part 1:", distance_traveled)


def part2():
    input2 = list(input)

    colors = "roygbv"
    current = "r"
    distance_traveled = 0

    while input2:
        current_index = colors.index(current)

        best_color = None
        best_distance = 0

        for color in set(input2):
            target_index = colors.index(color)

            distance = (target_index - current_index) % 6

            if distance == 0:
                distance = 6

            if distance > best_distance:
                best_distance = distance
                best_color = color

        input2.remove(best_color)

        distance_traveled += best_distance
        current = best_color

    print("Part 2:", distance_traveled)


part1()
part2()
```

***

### Description



<mark style="color:$primary;">**Part 1**</mark>

You ride the train to its first stop: a large farm surrounded by fields. The Elves explain that you're not actually here for anything the farm grows; apparently, this farm also collects _thunder_ from passing storms. This explains the surprisingly rumbly crates being loaded onto the train.

In an attempt to distance yourself from the noise, you take a walk and explore some of the farm. After a few minutes, you come across some Elves tinkering with an interesting-looking _robot_.

From a brief conversation, you learn that the robot's job is to follow a long series of colorful _waypoints_, automatically watering, fertilizing, and weeding as it travels. The Elves are trying to figure out _how far_ the robot's current program will take it.

The waypoints appear in a repeating pattern of six colors: _red_ (`r`), _orange_ (`o`), _yellow_ (`y`), _green_ (`g`), _blue_ (`b`), and _violet_ (`v`). The robot starts at a _red_ waypoint. So, the first few waypoints look like this:

```
roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv...
```

The robot has a _program_ (your puzzle input) which tells it which color of waypoint to go to next. The robot always goes to the very next waypoint of the indicated color. So, if the robot were at a _red_ waypoint, an instruction of `o` would cause it to travel a distance of `1` (to the waypoint directly in front of it), while an instruction of `r` would cause it to travel a distance of `6` before it found the next _red_ waypoint.

For example, using `^` to mark the robot's current position, suppose the robot had a program of `obbvb`:

```
roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
^ initial robot position

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
 ^ robot travels distance 1 to next orange waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
    ^ robot travels distance 3 to next blue waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
          ^ robot travels distance 6 to next blue waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
           ^ robot travels distance 1 to next violet waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
                ^ robot travels distance 5 to next blue waypoint
```

After these instructions, the robot has traveled a total distance of _`16`_.

Here are a few more examples:

* A robot with program `roygbv` would travel a total distance of _`11`_.
* A robot with program `vbgyor` would travel a total distance of _`30`_.
* A robot with program `vvvvvv` would travel a total distance of _`35`_.

However, the robot's actual program is much longer. _Starting at a red waypoint, what distance would the program cause the robot to travel?_



<mark style="color:$primary;">**Part 2**</mark>

Unfortunately, you've confirmed the Elves' suspicions: this program simply _won't take the robot far enough_.

The Elves would just give the robot a longer program, but some of the keys on their keyboard are broken, so they can't type the letters they need. The only thing they can do is _rearrange the colors in the existing program_.

However, they do know a trick for making the robot travel long distances. Whenever the robot is about to move, it should always get the instruction that would _cause it to move the furthest_. So, if the robot is at an _orange_ waypoint, it would be best if the robot's next instruction were `o` (for distance 6); if there aren't any `o` instructions left, the next-best instruction would be `r` (for distance 5), and so on.

So, your job is to rearrange the colors in the robot's program so that each color causes the robot to move as far as possible. For example, suppose the robot had an initial program of `rybryb`:

* The robot starts at a _red_ waypoint.
* The first instruction in the rearranged program could be `r` (distance 6), `y` (distance 2), or `b` (distance 4), so the first instruction should be `r`.
* The next instruction could again be `r` (distance 6), `y` (distance 2), or `b` (distance 4), so the next instruction should be `r`.
* Next, there are no more `r` instructions left to use; the options are `y` (distance 2) or `b` (distance 4). So, the next instruction should be `b`.
* Now, the options are `b` (distance 6) or `y` (distance 4), so the next instruction should again be `b`.
* Finally, the only instructions left are all `y`, so the last two instructions will both be `y` (distance 4, then distance 6).

So, the program `rybryb` could be rearranged into `rrbbyy`, giving a total distance of _`32`_.

Here are a few more examples:

* The program `vrvbvg` could be rearranged into `rvvvbg`, a total distance of _`33`_.
* The program `groovyyoyo` could be rearranged for a total distance of _`55`_.
* The program `roygbvroygbvroygbv` could be rearranged for a total distance of _`103`_.

Use the Elves' trick to rearrange the instructions in the program. Starting at a red waypoint, _what distance would the rearranged program cause the robot to travel?_
