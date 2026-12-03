# Chess Knight Mini games 

Three small interactive games about the chess knight, all on one page. No installs, no frameworks: just plain HTML, CSS, and JavaScript.

**Play it:** https://rsqian.github.io/Chess_Knight_heatmap/

## The games

### 1. How far can it jump?
Click any square to set the knight's start. A heatmap shows the minimum number of moves to reach every other square, and hovering over a square traces one shortest path to it.

The result is counterintuitive: a square diagonally next to the knight (b2 from a1) takes four moves, while the far corner (h8) takes only six.

### 2. Find the fork
A fork is a knight move that attacks two pieces at once. In **Puzzle** mode, find the square where a knight would attack both the queen and the rook. Your streak is tracked. In **Explore** mode, place any two pieces and see every fork square.

Only ten relative positions between two pieces can ever be forked by a knight, and the page finds them all by brute force.

### 3. Chase the drunk knight
The red knight jumps to a random legal square every turn. You control the green knight and win by landing on its square. Turn on **Hints** to see how many moves remain from each of your options.

Every game starts with the two knights on opposite colors. A knight changes square color on every move, so this guarantees you can always catch it.

## The math behind it

- **Shortest paths:** the heatmap uses breadth-first search (BFS). It expands outward one move at a time, so the first time a square is reached is guaranteed to be its shortest distance.
- **Fork geometry:** two pieces can be forked only if their offset (files, ranks) is one of (2,0), (0,2), (4,0), (0,4), (1,1), (3,3), (1,3), (3,1), (2,4), or (4,2).
- **Random walks:** a randomly moving knight visits a square in proportion to the number of exits it has. A center square has 8 exits and a corner has 2. The whole board has 168 knight moves, so the long-run share of time spent on a square is its exits divided by 336.


HTML, CSS, and vanilla JavaScript. Originally prototyped in Python with matplotlib. With the help of Claude Sonnet 5.5. 

Follow me on original chess game updates aiming to update weekly. 

