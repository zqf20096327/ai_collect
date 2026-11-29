# Deep Reinfocement Learning for Stocks

Full Paper Here: https://drive.google.com/file/d/1x67IaLpErVw9SwSBjWAdDtNEOcQSgje_/view?usp=sharing

This repository intends to leverage the power of Deep Reinforcement Learning for the Stock Market. The algorithm is based on Xiong et al Practical Deep Learning Approach for Stock Trading. However, instead of using the traditional DDPG algorithm, we use Twin-Delayed DDPG. Additionally, we constructed our system to be able to trade multiple stocks at once, instead of the "one stock at a time" approach that they adapted in their paper

[Check out my recent work at NexusTrade.io](https://nexustrade.io/). 

## Instructions

Simply clone the repository

```python
git clone https://github.com/austin-starks/Deep-RL-Stocks.git
```

And run:

```python
python main.py
```

And the algorithm will proceed to run with the stocks listed in stock_names (in main.py).

Currently, this system supports every stock in the S&P 500 and the Nasdaq. If you want to train/test this algorithm with stock(s) that are not in these indices, you can download the data using the "collect_data.ipynb" file and run it on the stock(s) that you desire

## Results

We trained and tested the agent across many configurations of states, reward functions and network architectures. Each chart below plots the agent's portfolio value (blue) against a buy-and-hold portfolio of the same stocks (orange) over the test period. These figures come from the [full paper](https://drive.google.com/file/d/1x67IaLpErVw9SwSBjWAdDtNEOcQSgje_/view?usp=sharing).

| Best result (mimics buy-and-hold) | Typical "good" result |
|:---:|:---:|
| ![Best result](images/fig2-best-result.png) | ![Typical good result](images/fig3-typical-good.png) |
| **Typical "bad" result** | **No learning** |
| ![Typical bad result](images/fig4-typical-bad.png) | ![No learning](images/fig5-no-learning.png) |

Across all of our experiments, none of the models significantly outperformed buy-and-hold. In many runs the agent learned to mimic buy-and-hold exactly, buying as many shares as possible at the start of the episode and never selling. In others it traded actively but never beat buy-and-hold by a meaningful margin, and in some it failed to train at all.

The biggest factor in the outcome was how the model's weights were initialized. Re-running the same experiment could produce wildly different results, while minor architectural changes made little difference. We could not replicate the results reported by Xiong et al., which suggests that DDPG and TD3 are too unstable to trade the stock market from price data alone.

## Contributing

Daniel Chang, Austin Starks, Justin Starks, and Ryan Oh contributed to this repository.

## References

Fujimoto, S., Van Hoof, H., & Meger, D. (2018, October 22). Addressing Function Approximation Error in Actor-Critic Methods. arxiv:1802.09477

Xiong, Z., Liu, X. Y., Zhong, S., Yang, H., & Walid, A. (2018). Practical deep reinforcement
learning approach for stock trading. arXiv preprint arXiv:1811.07522.
