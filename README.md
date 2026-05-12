# Retirement Product Modeling

## Project Overview

This project analyzes and compares multiple retirement products under longevity risk and extreme market conditions, including:

- Target Date Funds (TDF)
- GLWB (Guaranteed Lifetime Withdrawal Benefit)
- GMIB (Guaranteed Minimum Income Benefit)

The project focuses on the trade-off between:

- long-term investment growth
- downside protection
- retirement income stability
- longevity risk management

Rather than only comparing investment performance, this project attempts to decompose retirement products into:

1. investment account structure
2. guarantee mechanism
3. payout system
4. risk transfer design

---

## Research Motivation

As life expectancy continues to increase, retirement planning is no longer only an investment problem, but also a longevity risk management problem.

Traditional retirement products such as TDF provide efficient long-term market exposure, but lack downside protection and longevity guarantees.

On the other hand, GMxB products provide guaranteed retirement income mechanisms, but often sacrifice long-term growth due to:

- high annual fees
- participation limits
- cap/floor structures
- guarantee costs

This project aims to compare these structures under both normal and extreme market environments.

---

## Core Topics

### TDF Modeling
- Glide path reconstruction
- Asset allocation interpolation
- Lifecycle risk adjustment
- Sequence of returns risk

### GLWB Modeling
- Buffer / Cap / Floor structure
- Participation rate adjustment
- Investment account simulation
- Guaranteed lifetime withdrawal mechanism

### GMIB Modeling
- Roll-up rate modeling
- Step-up mechanism
- Guarantee base simulation
- Retirement income stabilization

### Stress Testing
- Extreme market shock (-4σ scenario)
- Tail risk analysis
- Longevity risk scenario analysis
- Unified shock path comparison

---

## Modeling Framework

The project separates each retirement product into two layers:

### 1. Investment Account
Represents actual market participation and portfolio growth.

### 2. Guarantee Structure
Represents retirement income protection mechanisms provided by insurance riders.

This decomposition allows fair comparison under the same market path.

The simulation framework includes:

- Glide path reconstruction
- Linear interpolation
- Fixed shock path simulation
- Extreme scenario stress testing
- Step-up condition modeling
- Roll-up guarantee base accumulation

---

## Key Findings

### TDF
- Highest long-term accumulation efficiency
- Strongest performance during accumulation phase
- Most exposed to market sequence risk

### GLWB
- Investment growth heavily constrained by fees and return caps
- True value appears only after account depletion
- Functions as an extreme longevity risk hedge

### GMIB
- Guarantee base becomes dominant retirement income source
- Performs better under longevity risk scenarios
- Trades liquidity and upside potential for income certainty

---

## Main Conclusion

There is no universally optimal retirement product.

- TDF is more efficient for long-term accumulation.
- GMIB becomes more attractive under extreme longevity scenarios.
- GLWB acts as a "last-line protection mechanism" against outliving retirement assets.

The optimal choice depends on:

- risk tolerance
- longevity expectations
- preference for certainty vs growth
- tolerance for market volatility

---

## Innovation Idea

This project also proposes a conceptual retirement structure that attempts to combine:

- TDF investment efficiency
- downside protection mechanisms

instead of embedding guarantees directly into the investment account like traditional GMxB products.

The idea is based on separating:

- market growth risk
- extreme downside risk

into different layers of retirement product design.

The project further discusses:

- risk transfer issues
- adverse selection problems
- scalability limitations
- external hedging possibilities

---

## Files

### `retirement_model_report.docx`
Full research report and product analysis.

### `retirement_model_simulation.xlsx`
Simulation model used for retirement product comparison.

---

## Limitations

- Excel-based modeling framework
- No full Monte Carlo simulation
- Simplified market assumptions
- Normal distribution assumption
- Not intended as actuarial pricing research

---

## Future Improvements

Potential future extensions include:

- Python-based Monte Carlo simulation
- Stochastic market modeling
- Utility-based retirement optimization
- Dynamic withdrawal strategies
- Hybrid TDF + protection structures
- Option-based downside hedging framework

---

## Author

NCCU Department of Risk Management and Insurance  
Focus areas:
- Retirement finance
- Risk management
- Financial modeling
- FinTech
- Insurance product analysis
