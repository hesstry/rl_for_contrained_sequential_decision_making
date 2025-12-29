# rl_for_constrained_sequential_decision_making
Description in title, a small project I did for ListenLabs where I decided to learn how to create my own custom RL environment and devise an appropriate reward-based shaping signal to beat GPT-5, it was a success.

Included in `rl_agent.ipynb` are all of my environment code, synthetic data creation, and analysis + visualizations on reward signal effects for goal completion.

Included in `test_model_on_puzzle.ipynb` is the trained model put to the test on the actual puzzle, beating GPT-5 on the leaderboard.

*Python 3.12 was used*

Problem Statement:

You are a bouncer at a club, and have to accept or reject people in queue. 

Each person fulfills zero or more categorical traits. Each category comes with a minimum desired count after 1000 acceptances.

The round ends when either:

1) You accept 1000 people
2) You deny 20000 people

You succeed if:
1) You accept 1000 people
2) Each categorical minimum is met

Desired property:
1) Minimized rejection counts

Below is training information about my model based on my environment.

It is observed that:
1) The model recognizes that fulfilling categorical minimums is important
2) The model understands that minimizing rejection counts is desired
3) Rewards increase as rejections decrease, and categorical fulfillments are reached

![alt text](https://github.com/hesstry/rl_for_constrained_sequential_decision_making/blob/main/output.png "Logo Title Text 1")
