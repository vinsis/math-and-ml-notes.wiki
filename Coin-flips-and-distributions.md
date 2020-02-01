Say you are given a coin with a bias `p`. In other words, the coin will show up heads with a probability `p`.

We define 
- H = coin shows up heads
- T = coin shows up tails

## Set 1: Basic questions on coin flips

### Question 1. How many times should I toss the coin until I get a heads?

At least one time. We get a distribution on the `number of times` which is a geometric distribution:
- Pr(number of times = k) = (1-p)<sup>k-1</sup>p(k)
- Expected value = 1/p
- Variance = (1-p)/p<sup>2</sup>

### Question 2. If I toss the coin `n` times, what is the probability that I get `k` heads?

This is a binomial distribution. 
- Pr(getting `k` heads from `n` tosses) = <sup>n</sup>C<sub>k</sub> (1-p)<sup>n-k</sup> p<sup>k</sup>
- Expected value = np
- Variance = np(1-p)

### Question 3. Let's say you are not told the bias of a coin. You toss the coin N times. You get `m` heads and `n = N-m` tails. What is the probability that the bias of the coin is `p`?

This is a beta distribution. 
- Pr(coin has bias `p` if we saw `m` heads and `n` tails) = Beta(m+1, n+1)
- Expected value = m / (m + n) (note that it only depends on the ratio `m/n`)
- Variance = mn /( (m+n+1)*(m+n)<sup>2</sup> )

---

## Set 2: Generalization of a coin-flip to a multi-sided object flip

We can ask the same questions we asked above but we need not limit our attention to a coin. A coin is just a two-sided object. What we if take an object with `N` sides. The above questions then become:


---

## Set 3: Generalization of discrete flips to continuous flips

