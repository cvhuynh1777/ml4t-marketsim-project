# Market Simulator with Transaction Costs
CS 7646 — Machine Learning for Trading  
Georgia Institute of Technology

---

## Project Overview

This project implements a **market simulator** that processes a sequence of trading orders and computes the value of a portfolio over time.

The simulator models realistic trading behavior by incorporating:
- Cash and equity accounting
- Transaction commissions
- Market impact (price slippage)

This simulator forms the foundation for later strategy evaluation and reinforcement learning projects.

---

## Learning Objectives

- Build a reusable market simulation engine
- Track portfolio value over time
- Model transaction costs realistically
- Understand how trading frictions affect performance
- Create infrastructure used by future trading strategies

---

## Simulator Capabilities

The simulator:
- Reads a CSV file of trading orders
- Executes BUY and SELL transactions
- Tracks holdings and cash balances
- Applies fixed commissions per trade
- Applies market impact on execution prices
- Computes total portfolio value for each trading day

---

## Key Features

### Transaction Costs
Each trade accounts for:
- A fixed commission per transaction
- Market impact that moves the execution price against the trader

This ensures performance results reflect realistic trading conditions rather than idealized assumptions.

---

### Accurate Portfolio Accounting
The simulator correctly handles:
- Multiple symbols
- Partial holdings
- Cumulative positions
- Cash balance updates
- Equity valuation using adjusted prices

---

## Outputs

The simulator returns:
- A single-column DataFrame
- Daily portfolio value from the first trade date to the last
- Values suitable for performance metric computation

These outputs are used directly in later projects for:
- Strategy evaluation
- Benchmark comparisons
- Sharpe ratio calculations

---

## Code Availability and Academic Integrity

The full implementation for this project is maintained in a **separate private repository**.

This separation is intentional and required to comply with **Georgia Tech academic integrity policies**, which prohibit public sharing of full course solutions. Sharing code privately with recruiters and employers is explicitly permitted.

This public repository focuses on:
- Project description
- Design decisions
- High-level behavior

The full implementation is available upon request.

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Market simulation logic
- Financial time series processing

---

## Author

Christina Huynh  
M.S. Computational Data Analytics  
Georgia Institute of Technology
