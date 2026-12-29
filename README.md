# The Sharp Price of Interval Adaptation in Prediction with Expert Advice

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/sharp-interval-regret.html) | [DOI](https://doi.org/10.5281/zenodo.25760159)

What does optimal long-run performance cost on shorter intervals in prediction with expert advice?

For N experts, one anytime forecaster attains a sharp leading constant simultaneously across intervals of length h ending at time t in the regime where log(Nt/h) diverges but is small compared with h. With two experts the leading price on short intervals is √(h log(t/h)). A joint variance calculation gives the transition to the many-expert regime without adding two separate worst-case penalties. A matching lower bound holds for each prescribed length under an order-optimal global regret guarantee. In the same moderate regime the algorithm adapts to every geometric discount, with effective length given by the sum of squared weights.

Keywords: prediction with expert advice, strongly adaptive regret, interval regret, discounted regret, minimax constants
