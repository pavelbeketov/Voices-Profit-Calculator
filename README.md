# Voices Profit Calculator — Path of Exile

A lightweight web-based calculator for evaluating the expected profitability of opening **Voices Cluster Jewels** in Path of Exile.

The tool uses probability-weighted expected value (EV) calculations to compare the potential returns from opening a Voices jewel against selling it unopened.

## Features

- **Expected Value Calculation** — Estimate the average market value of opening a Voices jewel.
- **Probability-Weighted Analysis** — Calculate EV using predefined outcome probabilities.
- **Profitability Comparison** — Compare expected returns against the market price of an unopened jewel.
- **Currency Conversion** — Convert Divine Orb prices into Chaos Orbs.
- **Decision Support** — Display whether opening or selling is more profitable on average.
- **Interactive Interface** — Modify market prices and recalculate results instantly with a button.

## Technologies

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Probability and Expected Value

No external libraries, backend, or installation required.

## How It Works

The calculator evaluates four possible Voices outcomes using the following probability weights:

| Passive Skills | Weight | Probability |
|---|---:|---:|
| 1 Passive | 5 | 0.5% |
| 3 Passives | 25 | 2.5% |
| 5 Passives | 300 | 30% |
| 7 Passives | 670 | 67% |
| **Total** | **1000** | **100%** |

These probabilities are hardcoded in the current version and should be verified against the relevant game version.

### Expected Value Formula

The expected value is calculated as:

\[
EV = \sum_{i=1}^{n} P_i \times V_i
\]

Where:

- **EV** — Expected value of opening a Voices jewel.
- **Pᵢ** — Probability of obtaining outcome i.
- **Vᵢ** — Market value of outcome i, expressed in Chaos Orbs.

For the four outcomes:

```text
EV = 0.005 × Price(1 Passive)
   + 0.025 × Price(3 Passives)
   + 0.300 × Price(5 Passives)
   + 0.670 × Price(7 Passives)
```

The expected profit is:

```text
Expected Profit = Expected Value - Unopened Voices Price
```

### Decision Logic

| Expected Profit | Recommendation |
|---|---|
| Positive | Opening has higher expected value |
| Negative | Selling unopened has higher expected value |
| Zero | Break-even |

A positive expected value does not guarantee profit on an individual opening.

## Usage

1. Download the project.
2. Open the HTML file in any modern web browser.
3. Enter the current Divine Orb to Chaos Orb exchange rate.
4. Enter the market prices for each Voices variant.
5. Enter the market price of an unopened Voices jewel.
6. Click **Calculate** to display the expected value and profitability comparison.

The calculator works locally and does not require an internet connection.

## Project Structure

The application is implemented in a single HTML file containing:

- HTML for the user interface.
- CSS for responsive styling.
- JavaScript for calculations and decision logic.

## Limitations

- Market prices must be entered manually.
- Outcome probabilities are predefined and not dynamically updated.
- Trading fees, liquidity, and transaction time are not modeled.
- The calculation represents a long-run statistical expectation, not a guaranteed individual result.
- No historical market data or external APIs are used.

## Project Purpose

This project demonstrates the practical application of probability and expected value to an economic decision-making problem in a virtual marketplace.

**Key concepts:**

- Expected value and probability distributions
- Weighted calculations
- Profitability analysis
- Scenario-based decision-making
- Interactive data presentation

## Author

**Paul Beketov**

[GitHub](https://github.com/pavelbeketov)
