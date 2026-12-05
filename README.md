
# European Option Pricing and Delta Hedging

A Python implementation of dynamic Delta hedging for European call options using the Black–Scholes model, with a focus on rebalancing frequency and hedging error analysis.

## Objectives

- Implement the Black–Scholes Delta for a European call option.
- Simulate stock price movements using Geometric Brownian Motion (GBM).
- Construct a dynamic Delta hedging strategy.
- Analyze the effect of different rebalancing frequencies on hedging errors.
- Evaluate hedging performance through statistical measures and visualizations.

## Model and Parameters

### 1. Stock Price Model

Stock price movements are simulated under the risk-neutral measure using Geometric Brownian Motion.

**GBM Equation**

```text
S(t + Δt) = S(t) × exp[(r - ½σ²)Δt + σ√Δt × Z]
```

where Z follows a standard normal distribution:

```text
Z ~ N(0, 1)
```

### 2. Black–Scholes Delta

For a European call option, Delta is calculated as:

```text
Call Delta = N(d₁)
```

where:

```text
d₁ = [ln(S/K) + (r + ½σ²)T] / (σ√T)
```

### 3. Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial Stock Price (S₀) | 100 |
| Strike Price (K) | 100 |
| Risk-free Rate (r) | 0.05 |
| Volatility (σ) | 0.20 |
| Time to Maturity (T) | 1 year |
| Trading Days | 252 |
| Number of Simulated Paths | 1,000 |

## Methodology

### 1. Stock Price Simulation

- Simulate stock price paths using GBM.
- Generate 1,000 independent paths over 252 trading days.
- Use the same simulated paths to compare different hedging strategies.

### 2. Dynamic Delta Hedging

- Calculate the Black–Scholes Delta at each rebalancing date.
- Maintain a stock position corresponding to the calculated Delta.
- Adjust the stock position as the underlying stock price and remaining time to maturity change.

### 3. Cash Account Management

The cash account is updated by accounting for interest accrual and stock transactions.

**Cash Account Equation**

```text
B(t) = B(t-1) × exp(rΔt) - Trade(t) × S(t)
```

where Trade(t) represents the change in the stock position.

### 4. Hedging Error

At maturity, the hedging error is calculated as:

**Hedging Error Equation**

```text
E(T) = B(T) + H(T) × S(T) - max(S(T) - K, 0)
```

where H(T) is the stock position held into maturity.

- A positive hedging error indicates a surplus.
- A negative hedging error indicates a shortfall.

### 5. Rebalancing Frequency

Three hedging strategies are compared:

- Daily rebalancing (every 1 day)
- Weekly rebalancing (every 5 days)
- Monthly rebalancing (every 21 days)

## Results

The hedging performance is evaluated across 1,000 simulated stock price paths.

### 1. Statistical Analysis

| Hedging Interval | Mean Error | MAE | Std |
|---|---:|---:|---:|
| 1 Day | 0.002763 | 0.320342 | 0.434994 |
| 5 Days | 0.030992 | 0.721135 | 0.963790 |
| 21 Days | 0.058744 | 1.430645 | 1.866089 |

Mean Absolute Error (MAE) is defined as:

```text
MAE = (1/M) × Σ|E(i)|
```

where M is the number of simulated paths and E(i) is the hedging error of the i-th path.

### 2. Hedging Error Distribution

The distributions of hedging errors are compared using histograms for each rebalancing strategy.

- Daily rebalancing produces a narrower distribution around zero.
- Weekly rebalancing results in a wider distribution.
- Monthly rebalancing shows the largest dispersion in hedging errors.

### 3. Key Findings

- Daily rebalancing produces the smallest MAE and standard deviation.
- Hedging errors increase as the rebalancing interval becomes longer.
- The 21-day strategy produces an MAE approximately 4.47 times larger than the daily strategy.
- More frequent rebalancing generally improves hedging accuracy under the assumptions of the Black–Scholes framework.

## Limitations

- Assumes constant volatility and a constant risk-free interest rate.
- Stock prices follow Geometric Brownian Motion.
- Considers only European call options.
- Does not include transaction costs or bid-ask spreads.
- Uses discrete-time rebalancing rather than continuous hedging.
- Assumes a frictionless market and continuous interest accrual.

## Tools and Libraries

- Python
- NumPy
- SciPy
- Matplotlib
- Google Colab

## Conclusion

This project demonstrates how dynamic Delta hedging can be implemented using Python and the Black–Scholes model.

The simulation results show that hedging frequency has a significant impact on hedging performance. More frequent rebalancing reduces hedging errors under the model assumptions, highlighting the importance of discrete-time adjustments in practical option hedging.

