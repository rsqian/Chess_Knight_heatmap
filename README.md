# Chess_Knight_heatmap
An interactive heatmap showing the minimum number of knight moves from any square to every other square on a chessboard.

Knight distance heatmap

Pick any square on the board and see how many moves a chess knight needs to reach every other square. The page runs a breadth-first search (BFS) in your browser: starting from the chosen square, it expands outward one move at a time, so the first time a square is reached is guaranteed to be its shortest distance. Distances are shown as a color gradient, and hovering over a square traces one shortest path to it.

The result is counterintuitive. A square diagonally next to the knight, like b2 from a1, takes four moves, while the far corner h8 takes only six. Knight distance doesn't follow our sense of "close" and "far".

Built with plain HTML, CSS, and JavaScript. Originally prototyped in Python with matplotlib.
