# The Sharp Price of Interval Adaptation in Prediction with Expert Advice

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/sharp-interval-regret.html) | [DOI](https://doi.org/10.5281/zenodo.25770173)

What is the sharp cost of competing with the best expert on every interval while retaining optimal regret over the full horizon?

For two experts and losses in the unit interval, the leading regret on an interval of length h ending at time t is √(h log(t/h)) when log(t/h) diverges more slowly than h. With more experts, a joint variance bound captures the transition between the cost of locating the interval and that of identifying the best expert. One anytime algorithm also handles geometric discounts in this regime. This version extends the analysis to comparators that switch experts and to slowly varying weights, including regimes where regret grows linearly.

Keywords: prediction with expert advice, strongly adaptive regret, interval regret, tracking regret, discounted regret
