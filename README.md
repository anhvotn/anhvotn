# Hi, I'm Anh

I worked as a Data Analyst in Swiss banks. In my own time, I test volatility paper trading and whether reinforcement learning methods from courses and papers hold up on real market data.

## What I found

I tested reinforcement learning agents for FX trading, futures, multi-asset portfolios and goal-based wealth management. I also tried to replicate Zhang, Zohren and Roberts (2020) - Deep Reinforcement Learning for Trading. *The Journal of Financial Data Science*, 2(2), 25–40. https://arxiv.org/abs/1911.10107. Each agent had to beat a simple rule over walk-forward periods it hadn't seen, after trading costs, and do better than 95% of random strategies. None of them passed. The same reasons came up in every project.

**The signal is weak.** RL solves a control problem, but trading on daily data is mostly a prediction problem. An agent can only learn when to buy or sell if past prices say something about future returns. In daily FX, ETF and futures data that information is tiny compared with the noise. With nothing real to predict, a good optimiser ends up fitting noise.

**The data is short.** Twenty years of daily bars gives about 5,000 observations per market, spread over different regimes such as low rates, the 2008 crisis and the 2022 rate hikes. A neural network agent has thousands of parameters. It can fit the training years almost perfectly and then lose that edge in the next period. Changing only the random seed changed the results a lot, which is a sign of overfitting.

**Costs remove what is left.** RL agents tend to trade often, because small changes in the inputs flip their positions. Spreads, commissions and financing cost a few basis points each time, which is more than the edge the agents found. A turnover penalty reduced trading, but it pushed the agents towards a slow trend rule, and that rule was already the benchmark.

**Published results are hard to reproduce.** Many papers report one backtest over a favourable period, without a comparison against random strategies. The Zhang, Zohren and Roberts results didn't hold on ETF stand-ins and later data, and a trend-following strategy with a Sharpe ratio of 0.24 fell below the random-strategy level of 0.35.

**Exact models need inputs nobody knows.** G-Learner solves the allocation problem exactly, but only if you give it expected returns. Estimated from history, these carry large errors, and the optimiser leans on them. A fixed 60/40 mix makes no forecast, so it has nothing to get wrong, and it did as well or better.

The negative results don't come from the code. The environments, agents and evaluation tools are tested (the FX project alone has 36 unit tests) and can be reused for other markets and strategies. Walk-forward splits, random-strategy benchmarks, realistic costs and financing are all built in, so a new idea can be checked properly in a few steps. The limit is the data. Free sources give daily prices for a few decades, which is too little and too coarse for an agent to find a real edge. With richer data, such as intraday prices, order books or longer histories across many more markets, the same code could be run again without changes.

One practical result came out of the work. When rebalancing a portfolio with a tolerance band, trading each holding back to the edge of the band instead of to its target cut costs by about a third in my tests. That rule is now the [band rebalancer](https://github.com/anhvotn/band-rebalancer).

RL is better suited to settings with plenty of data and stable conditions, such as order execution and market making on order-book data, where an agent sees millions of events and the costs are known in advance.

## Projects

- [drl-fx-agent](https://github.com/anhvotn/drl-fx-agent): a deep RL agent for FX trading, tested walk-forward against simple rules and random benchmarks
- [g-learner-wealth-management](https://github.com/anhvotn/g-learner-wealth-management): G-Learner (Dixon & Halperin 2020) for goal-based wealth management and index tracking
- [band-rebalancer](https://github.com/anhvotn/band-rebalancer): a browser tool that turns portfolio drift into whole-share orders ([open it](https://anhvotn.github.io/band-rebalancer/))

## Disclaimer

The materials here may be work in progress and may contain errors or imperfections. They are shared for learning and discussion, and they are not investment advice.
