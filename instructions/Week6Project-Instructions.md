100 points · Due Monday 30 November, 11:59 PM CT

Submit: a link to your GitHub repository

In Assignment 6 your agent learned a corridor with three squares and two moves. This week it learns a game with thousands of positions and nine moves — using exactly the same update rule.

Nobody will tell it the rules of strategy. It will not be shown a single good game. It will play tens of thousands of times against a random opponent and work out what wins.

Then you are going to beat it, and explain why you could.



Part 1 — The game engine (10 points)
You are given this. Do not change it — it is the world your agent lives in, not the part you are learning.



import random
 
# The eight ways to win: three rows, three columns, two diagonals,
# written as positions on a board numbered 0-8 left to right, top to bottom.
WINS = [(0,1,2),(3,4,5),(6,7,8),(0,3,6),(1,4,7),(2,5,8),(0,4,8),(2,4,6)]
 
 
def winner(board):
    """Return 'X', 'O', 'draw', or None if the game is still going."""
    for a, b, c in WINS:
        if board[a] != '.' and board[a] == board[b] == board[c]:
            return board[a]
    return 'draw' if '.' not in board else None
 
 
def moves(board):
    """Every empty square, as a list of positions."""
    return [i for i, c in enumerate(board) if c == '.']
 
 
def play(board, pos, mark):
    """Return a NEW board with mark placed at pos. Boards are never edited in place."""
    return board[:pos] + mark + board[pos+1:]
 
 
def show(board):
    for r in range(0, 9, 3):
        print(' ' + ' | '.join(board[r:r+3]))
 
A board is a nine-character string. '.........' is empty; 'X...O....' has X in the top left and O in the middle.

Answer these three (10 points):

Why does play() build a new string instead of changing the old one? (Think about what your Q-table uses as its keys.)
winner() can return four different things. What does each one mean to the agent?
How many squares does moves() return on an empty board, and how many after four turns?
Part 2 — Write the agent (30 points)


ALPHA   = 0.3     # learning rate
GAMMA   = 0.9     # discount - how much future reward matters
EPSILON = 0.2     # 20% of moves are random, so it keeps exploring
 
Q = {}            # board string -> {position: value}
 
 
def qrow(board):
    """Get this board's row of the Q-table, creating it the first time we see it."""
    if board not in Q:
        Q[board] = {m: 0.0 for m in moves(board)}
    return Q[board]
 
 
def choose(board, rng):
    """Pick a move: explore at random, or take the best one we know about."""
    row = qrow(board)
    if rng.random() < EPSILON:
        return rng.choice(moves(board))
    return max(row, key=row.get)
 
 
def update(board, action, reward, next_board, rng):
    """Apply the Q-learning rule. This is the same line you wrote in Assignment 6."""
 
    # If the game ended there is no next position, so future value is 0.
    # Otherwise it is the best move available from where we landed.
    if next_board is None:
        future = 0.0
    else:
        future = max(qrow(next_board).values())
 
    # ----- YOU WRITE THIS LINE -----
    Q[board][action] = _______________________________________
2.1 Complete the update line (20 points) — the same rule as Assignment 6, with future standing in for the best next value.

2.2 Choose your rewards (10 points)

Your agent needs to be told what winning is worth. Pick values for these three and justify each in a sentence:



REWARD_WIN  = ___
REWARD_LOSS = ___
REWARD_DRAW = ___
There is no single right answer. Think about whether a draw should be treated as a mild success or a mild failure, and what happens if losing costs nothing.



Part 3 — Train it and measure (25 points)
Write a training loop that plays 50,000 games: your agent is X, a random opponent is O, and after every game you update the Q-table.

Then write an evaluate() function that plays 1,000 games with exploration turned off and reports win, draw and loss rates.

3.1 Baseline before training (5 points)

Evaluate with an empty Q-table — your agent is playing at random. You should get roughly 57% wins. Report yours, and explain why a random player wins more than half the time.

3.2 Train and track (12 points)

Evaluate every 5,000 episodes and report the results as a table or a plot. Mine reached about 96% by 5,000 games and 98% by 50,000.

3.3 Read the curve (8 points)

Where does most of the improvement happen? What does the shape tell you about how much the last 40,000 games were worth?

Part 4 — Beat it (30 points)
This is the real assignment.

4.1 Play it yourself (10 points)

Write a loop that lets you play against the trained agent. Play at least five games and report the results honestly.

You will probably win. Say so if you do.

4.2 How many positions does it actually know? (10 points)



print(f"Positions in the Q-table: {len(Q):,}")
There are 5,478 legal Tic-Tac-Toe positions. Mine learned 2,175.

Where did the other 3,303 go? Think about which positions can only occur if someone plays well.

4.3 Explain the gap (10 points)

Your agent wins 98% against random and loses to you. Both of those numbers are correct and they are not in conflict. Explain why, in your own words.

Then connect it to something else you have seen this term — the model that confused shirts with coats, or a classifier that worked on your own desk and nowhere else. What is the common failure?



Part 5 — How you used AI (5 points)
ai_use.md — what you asked for, one thing you refused, one thing you still cannot explain.



What to submit
A GitHub repository week6-tictactoe-ai with:

Your notebook or .py files
README.md — your answers to Parts 1, 3 and 4, with your training numbers
ai_use.md
Your name at the top
(The original brief asked for five separate files. One notebook is fine and easier to run — the grading is on the agent and your analysis, not the folder layout.)
