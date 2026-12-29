# Ramsey growth model: dynamic programming and Q-learning

Coursework from my MSc at HSE University, revised after submission.
Author: Job Nagarmi Sowah

## Question
How do value iteration, Q-iteration, policy iteration and tabular Q-learning compare when solving a Ramsey model with partial depreciation and irreversible investment?

## Model
Log utility; output k^0.3; discount factor 0.95; depreciation 0.10; capital grid from 0.01 to 5. No external data.

## Results
- Value, Q- and policy iteration give the same policy on a 1,000-point grid. Its steady state (2.622) is close to the analytical value (2.626).
- On a 100-point grid, Q-learning matches value iteration exactly after 1,000,000 sampled updates (73% of grid points after 200,000).
- Below the steady state, the policy is well approximated by a log-linear rule (slope 0.69, R² = 0.99). This is an approximation, not a closed-form solution.

## Limitations
One parameterisation, no uncertainty, and a small grid for Q-learning. The deterministic environment and uniform sampling make learning much easier than in most applications.

## Run
Python 3 with `numpy`, `matplotlib` and `statsmodels`. Run all cells in order.
