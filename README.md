# European Option Pricing and Delta Hedging

A Python implementation of dynamic Delta hedging for European call options using the Black–Scholes model. This project investigates how different rebalancing frequencies affect hedging performance through Monte Carlo simulation and statistical error analysis.

## Objectives

- Implement the Black–Scholes price and Delta for a European call option.
- Simulate stock price movements using Geometric Brownian Motion (GBM).
- Construct a dynamic Delta hedging strategy.
- Compare hedging errors under different rebalancing frequencies.
- Evaluate hedging performance across multiple simulated stock price paths using statistical measures and visualizations.

## Model and Parameters

### 1. Stock Price Model

The underlying stock price is modeled using Geometric Brownian Motion under the risk-neutral measure.

**GBM Equation**

```text
dS(t) = r * S(t) * dt + sigma * S(t) * dW(t)
```

The corresponding discrete-time process is:

```text
S(t + dt) = S(t) * exp[(r - 0.5 * sigma^2) * dt
                       + sigma * sqrt(dt) * Z(t)]
```

where Z(t) follows a standard normal distribution:

```text
Z(t) ~ N(0, 1)
```

### 2. Black–Scholes Model

The price of a European call option is given by:

```text
C = S * N(d1) - K * exp(-r * T) * N(d2)
```

where:

```text
d1 = [ln(S/K) + (r + 0.5 * sigma^2) * T] / (sigma * sqrt(T))

d2 = d1 - sigma * sqrt(T)
```

The Delta of a European call option is:

```text
Delta = dC/dS = N(d1)
```

Here, N(.) denotes the cumulative distribution function of the standard normal distribution.

### 3. Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial Stock Price (S0) | 100 |
| Strike Price (K) | 100 |
| Risk-free Rate (r) | 0.05 |
| Volatility (sigma) | 0.20 |
| Time to Maturity (T) | 1 year |
| Trading Days | 252 |
| Number of Simulated Paths | 1,000 |

## Methodology

### 1. Stock Price Simulation

- Simulate stock price paths using the discrete-time GBM process.
- Generate 1,000 independent stock price paths over 252 trading days.
- Use the same simulated paths to compare different hedging strategies.
- Set a fixed random seed to ensure reproducibility.

### 2. Dynamic Delta Hedging

- Calculate the Black–Scholes Delta at each rebalancing date.
- Maintain a long position in the underlying stock to hedge a short European call option.
- Adjust the stock position as the underlying stock price and time to maturity change.
- Keep the stock position unchanged between rebalancing dates.

### 3. Cash Account Management

The cash account is initialized using the premium received from selling the European call option and the cost of purchasing the initial stock position.

The cash balance is updated by accounting for interest accrual and stock transactions:

```text
B(t) = B(t-1) * exp(r * dt) - Trade(t) * S(t)
```

where Trade(t) represents the change in the stock position. A positive trade amount represents a stock purchase and a cash outflow, while a negative trade amount represents a stock sale and a cash inflow.

### 4. Hedging Error

At maturity, the hedging error is calculated as:

```text
E(T) = B(T) + H(T) * S(T) - max(S(T) - K, 0)
```

where:

- B(T) is the terminal cash balance.
- H(T) is the stock position held at maturity.
- S(T) is the terminal stock price.
- max(S(T) - K, 0) is the payoff of the European call option.

A positive hedging error indicates a surplus, while a negative hedging error indicates a shortfall.

### 5. Rebalancing Frequency

Three rebalancing strategies are compared:

- Daily rebalancing: every 1 trading day.
- Weekly rebalancing: every 5 trading days.
- Monthly rebalancing: every 21 trading days.

## Results

The hedging strategies are evaluated across 1,000 simulated stock price paths.

### 1. Statistical Analysis

Three statistical measures are used to evaluate hedging performance:

- **Mean Error:** The average signed hedging error.
- **Mean Absolute Error (MAE):** The average absolute magnitude of hedging errors.
- **Standard Deviation (Std):** The dispersion of hedging errors around their mean.

The results are:

| Hedging Interval | Mean Error | MAE | Std |
|---|---:|---:|---:|
| 1 Day | -0.001488 | 0.307641 | 0.417134 |
| 5 Days | -0.017037 | 0.678132 | 0.905157 |
| 21 Days | 0.048693 | 1.470789 | 1.914552 |

The Mean Absolute Error is calculated as:

```text
MAE = (1/M) * sum(|E(i)|), for i = 1, ..., M
```

where M is the number of simulated paths and E(i) is the hedging error of the i-th path.

### 2. Hedging Error Distribution

Histograms are used to compare the distributions of hedging errors under the three rebalancing strategies.

- Daily rebalancing produces the narrowest distribution around zero.
- Weekly rebalancing results in a wider distribution.
- Monthly rebalancing shows the largest dispersion.

### 3. Key Findings

- Daily rebalancing produces the smallest MAE and standard deviation.
- Hedging errors generally increase as the rebalancing interval becomes longer.
- The 21-day strategy produces an MAE approximately 4.78 times larger than the daily strategy.
- More frequent rebalancing improves hedging accuracy under the assumptions of the Black–Scholes framework.

## Model Assumptions and Limitations

The simulation is conducted under the following assumptions:

- The risk-free interest rate and volatility are constant.
- The underlying stock pays no dividends.
- There are no transaction costs or taxes.
- Borrowing and lending are possible at the same risk-free interest rate.
- Fractional shares can be traded.
- The market is frictionless.

Additional limitations include:

- Stock prices are assumed to follow Geometric Brownian Motion.
- Only European call options are considered.
- Hedging is performed at discrete time intervals rather than continuously.
- The effects of transaction costs and bid-ask spreads are not included.

## Tools and Libraries

- Python
- NumPy
- SciPy
- Matplotlib
- Google Colab

## Conclusion

This project demonstrates the implementation of dynamic Delta hedging for European call options using Python and the Black–Scholes model.

The simulation results show that rebalancing frequency has a significant impact on hedging performance. Daily rebalancing produces the smallest mean absolute hedging error, while less frequent rebalancing leads to larger hedging errors.

These findings illustrate the trade-off between hedging accuracy and rebalancing frequency. Although more frequent adjustments improve hedging accuracy under the model assumptions, they also require more trading activity.

Since transaction costs are not included in this simulation, further analysis incorporating transaction costs would be necessary to evaluate the practical trade-off between hedging accuracy and trading costs.
