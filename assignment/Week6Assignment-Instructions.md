100 points · Due Monday 30 November, 11:59 PM CT

Every model you have built so far learned from labelled examples. Someone told it the right answer 60,000 times and it adjusted until it agreed.

Reinforcement learning has no labels. Nobody tells the agent the right answer. It tries something, gets a reward or nothing, and has to work out for itself which of its earlier choices were worth making.

Comment your code to the standard in Assignment 5 — why a line is there, not what it does. Worth 5 points.



Part 1 — Learning by hand (25 points)
Here is the whole world. Four squares in a row. The agent starts at A and wants to reach GOAL.



   [ A ] --- [ B ] --- [ C ] --- [ GOAL ]
 
Two actions: left or right
Reaching GOAL pays a reward of 10. Every other move pays 0
Moving left from A keeps you at A
The agent keeps a table of what it thinks each action is worth in each square. It starts at zero everywhere — it knows nothing.

This is the update rule. After every move:



Q(state, action)  <-  Q(state, action) + α × [ reward + γ × (best Q in the new state) − Q(state, action) ]
Use α = 0.5 (learning rate) and γ = 0.9 (discount).

In plain English: nudge my current guess halfway towards what just happened, plus 90% of what I think the next square is worth.

1.1 The first reward (10 points)
The agent is at C and moves right into GOAL. Reward 10. GOAL is the end, so the best Q in the new state is 0.

Calculate Q(C, right) after four separate visits, showing each step. The first one is done for you:



Visit 1:  Q = 0 + 0.5 × (10 + 0.9×0 − 0)   = 5.0
Visit 2:  Q = 5.0 + 0.5 × (10 + 0 − 5.0)   = ____
Visit 3:  Q = ____ + 0.5 × (10 + 0 − ____) = ____
Visit 4:  Q = ____ + 0.5 × (10 + 0 − ____) = ____
Then answer: what number is this creeping towards, and why does it never quite arrive?

1.2 Reward travelling backwards (10 points)
Now the interesting bit. Suppose Q(C, right) is currently 5.0, and the agent moves right from B into C.

It gets no reward for this. Moving into C pays nothing.

Calculate Q(B, right):



Q(B, right) = 0 + 0.5 × (0 + 0.9 × 5.0 − 0) = ____
Then answer in your own words: B paid nothing, so why did its value go up? What has the agent worked out?

1.3 What γ is for (5 points)
Suppose you set γ = 0 instead of 0.9 and redo question 1.2. What answer do you get?

Explain what that means about an agent with γ = 0 — what can it see, and what is it blind to?



Part 2 — Build it (35 points)
Now write the same thing in code and let it run thousands of times.



import random
random.seed(7)          # fixes the randomness so your results match mine
 
STATES  = ['A', 'B', 'C', 'GOAL']
ACTIONS = ['left', 'right']
 
ALPHA   = 0.5      # learning rate - how far we move towards each new estimate
GAMMA   = 0.9      # discount - how much we care about future reward
EPSILON = 0.3      # 30% of the time, ignore what we know and try something random
 
 
def step(state, action):
    """Move the agent. Returns the new state and the reward collected."""
    i = STATES.index(state)
    # Moving left from A keeps you at A; you cannot walk off either end
    j = max(0, i - 1) if action == 'left' else min(3, i + 1)
    new_state = STATES[j]
    return new_state, (10 if new_state == 'GOAL' else 0)
 
 
# The table the agent learns. One row per square, one column per action,
# every value starting at zero because it knows nothing yet.
Q = {s: {a: 0.0 for a in ACTIONS} for s in STATES[:3]}
 
 
for episode in range(500):
    state = 'A'                       # every episode starts back at A
    for move in range(50):            # give up after 50 moves if it gets lost
        if state == 'GOAL':
            break
 
        # EXPLORE or EXPLOIT: sometimes guess, otherwise take the best known action
        if random.random() < EPSILON:
            action = random.choice(ACTIONS)
        else:
            action = max(Q[state], key=Q[state].get)
 
        new_state, reward = step(state, action)
 
        # The value of the best move available from where we just landed.
        # GOAL has no moves out of it, so it is worth 0.
        next_best = 0.0 if new_state == 'GOAL' else max(Q[new_state].values())
 
        # ----- YOU WRITE THIS LINE -----
        # Apply the update rule from Part 1 to Q[state][action]
        Q[state][action] = ______________________________________
 
        state = new_state
 
 
for s in STATES[:3]:
    print(f"{s}:  left={Q[s]['left']:6.2f}   right={Q[s]['right']:6.2f}")
2.1 Complete the update line (15 points)
One line. It is the rule you used by hand in Part 1, written in Python.

2.2 Run it and report the table (10 points)
Paste your output. With seed(7) you should get:



A:  left=  7.29   right=  8.10
B:  left=  7.29   right=  9.00
C:  left=  8.10   right= 10.00
2.3 Read the table (10 points)
Three questions:

Which action does the agent prefer in each square? Does that make sense?
Q(C,right) is 10, Q(B,right) is 9, Q(A,right) is 8.1. Those are 10, 10×0.9 and 10×0.9². Explain why distance from the goal shows up as a power of γ.
Nobody ever told the agent that right was correct. How did it find out?
Part 3 — Break it (35 points)
Change one setting at a time. Keep everything else the same and keep the seed.

3.1 Turn off exploration — EPSILON = 0 (12 points)
Run it. Report the table.

Then explain what happened. The agent starts knowing nothing, so every action looks equally good — and it never tries anything it has not already decided is best. What does that do to it?

3.2 Turn off the future — GAMMA = 0 (12 points)
Run it. Report the table.

Most of the table stays at zero. Say exactly which entries learned anything and why only those. Connect this to your answer in 1.3.

3.3 Explore constantly — EPSILON = 1.0 (11 points)
Run it. Report the table.

The values look reasonable. So is this a good setting? Think about the difference between learning good moves and making them.



Part 4 — How you used AI (5 points)
In ai_use.md:

What you asked for and what you got
One suggestion you did not take, and why
One thing in this assignment you still cannot fully explain
What to submit
One Colab notebook with Parts 1 to 3, plus ai_use.md. Your name in the first cell. Run it top to bottom before downloading.
