# Fleet Investment & Maintenance Strategy

## Project Overview

This individual graduate project evaluates fleet investment and maintenance strategies for a proposed equipment rental facility. The analysis combines mathematical optimization, decision analysis, and Monte Carlo simulation to assess expected profitability, resource allocation, and financial risk under uncertainty.

**Institution:** Simon Business School, University of Rochester  
**Course:** GBA 468 – Prescriptive Analytics  
**Project Type:** Individual Graduate Project  
**Completed:** December 2026  

## Business Objective

Determine the preferred equipment fleet and maintenance strategy while accounting for acquisition budget, storage capacity, equipment requirements, and uncertainty in rental demand and repair expenses.

## Analytical Methodology

### 1. Integer Optimization
- Developed integer programming models using PuLP.
- Maximized expected annual profit subject to resource constraints.
- Identified optimal fleet configurations for three maintenance arrangements.

### 2. Decision Analysis
- Constructed payoff matrices for alternative repair environments.
- Evaluated expected monetary values, profit variability, and financial risk.

### 3. Monte Carlo Simulation
- Conducted 10,000 simulation trials.
- Utilized 20 years of historical rental activity.
- Evaluated commercial and combined financial uncertainty.

### 4. Exact Scenario Analysis
- Evaluated 60 weighted scenarios.
- Calculated expected profitability and target achievement probabilities.
- Validated simulation-based findings.

### 5. Risk Decomposition
- Evaluated the relative contributions of operational and commercial risk.
- Translated analytical findings into strategic business recommendations.

## Key Findings

Limited maintenance coverage was identified as the preferred strategy among the three optimized alternatives evaluated.

| Performance Metric | Modeled Result |
|---|---:|
| Recommended Investment | $643,000 |
| Optimal Fleet Size | 19 units |
| Expected Annual Profit | $182,105 |
| Probability of Achieving Profit Target | 86.25% |
| Reduction in Operational Profit Variability | 58.09% |
| Commercial Risk Contribution to Profit Variance | 85.5% |

The analysis demonstrated that additional maintenance coverage does not necessarily produce a more favorable financial outcome. Rental demand management and equipment utilization were identified as important strategic priorities.

## Technologies & Tools

- Python
- Jupyter Notebook
- Pandas
- NumPy
- PuLP
- Matplotlib

## Repository Contents

- `Fleet_Investment_Analysis.ipynb`: Optimization models, decision analysis, simulations, scenario validation, and financial risk visualizations.
- `README.md`: Project overview, methodology, and key findings.

## Model Assumptions & Limitations

The analysis assumes that historical rental years are equally likely, rental rates remain fixed, and operational and commercial risks are independent.

The optimization models maximize expected annual profit for each maintenance arrangement rather than directly maximizing the probability of achieving the profit target.

All financial results represent modeled outcomes rather than realized business performance.

## Data Availability

This project was completed as part of a graduate-level academic course. Original case materials and course-provided datasets are intentionally excluded from this repository.

The notebook is provided to demonstrate the analytical methodology, optimization techniques, simulation methods, and decision-making framework. The analysis cannot be reproduced in full without the underlying datasets.

## Author

Leslie Acosta  
MS in Business Analytics Candidate  
Simon Business School | University of Rochester
