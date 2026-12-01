# Soybean Meal Protein Isolate Production: Process Simulation and Techno-Economic Analysis

## 1. Overview

This repository contains the computational models developed to investigate the economic viability of commercial-scale soybean meal protein isolate (SMPI) production from defatted soybean meal (DSM).

The study integrates steady-state process simulation, component-level material balances, equipment costing, capital investment estimation, annual operating cost analysis, discounted cash flow modeling, and sensitivity analysis.

Two independent computational models evaluate the same production process using different capital cost estimation approaches: the **Bare Module method** and the **Lang Factor method**. These implementations provide a comparative framework for examining how capital estimation assumptions, process performance, operating expenditure, and financial requirements influence the economic feasibility of SMPI production.

## 2. Research Questions

The study addresses the following research questions:

1. What process performance is obtained in terms of protein recovery, product purity, and production capacity under the specified processing conditions?

2. What economic feasibility is indicated by the capital requirements, operating costs, and financial performance of the simulated SMPI production facility?

3. How does the estimated minimum selling price respond to changes in selected process and economic parameters?

## 3. Process Simulation

The production process was simulated in Python using BioSTEAM and ThermoSteam. Seven components were represented in the simulation: water, protein, fiber, carbohydrate, ash, ammonium hydroxide (NH₄OH), and hydrochloric acid (HCl).

The continuous production process consists of four stages:

- **Stage 1: Alkaline Extraction.** Solubilization of protein from defatted soybean meal using an aqueous ammonium hydroxide solution, followed by separation of the protein-rich extract from the insoluble residue.

- **Stage 2: Isoelectric Precipitation.** Recovery of solubilized protein through the addition of hydrochloric acid solution, resulting in the formation of protein curd and separation of whey effluent.

- **Stage 3: Washing.** Removal of residual soluble carbohydrates and minerals from the protein curd to improve product purity.

- **Stage 4: Drying.** Removal of moisture from the washed protein curd to obtain the final soybean meal protein isolate.

Component-level and overall material balance checks are incorporated into both models to verify consistency between the calculated material flows and the BioSTEAM process representation.

## 4. Summary of Base Case Assumptions

### Process Assumptions

- DSM feed rate: 5,000 kg/h
- Annual operating time: 7,920 hours
- DSM protein content: 48%
- DSM to solvent mass ratio: 1:10
- Ammonium hydroxide concentration: 0.25% by mass
- Extraction temperature: 52.5 °C
- Protein extraction efficiency: 70%
- Hydrochloric acid solution concentration: 1 N
- Protein precipitation efficiency: 95%
- Protein retention during washing: 98%
- Final product moisture: 10%

### Economic and Financial Assumptions

- DSM feedstock price: $369.15/tonne
- Annual labor cost: $3.5 million
- Steam price: $14.05/GJ
- Plant operating lifetime: 20 years
- Construction period: 2 years
- Target internal rate of return: 15%
- Corporate income tax rate: 21%
- Working capital: 5% of fixed capital investment
- First-year operating capacity: 50%
- Depreciation method: MACRS seven-year schedule

## 5. Capital Cost Estimation

Both computational models estimate purchased equipment costs for seven major processing units, comprising three mixing tanks, three centrifuges, and one dryer. Equipment costs are estimated using capacity-based cost correlations and adjusted to an assumed 2024 cost basis using the Chemical Engineering Plant Cost Index (CEPCI).

### 5.1. Bare Module Method

The Bare Module approach estimates capital investment by applying equipment-specific factors to the purchased cost of each processing unit.

Bare Module factors of 4.16, 2.03, and 3.10 are applied to mixing tanks, centrifuges, and the dryer, respectively. An additional allowance of 18% for contingency and fees is incorporated into the combined Bare Module equipment cost to estimate fixed capital investment.

Working capital is estimated at 5% of fixed capital investment and included in the total capital investment.

### 5.2. Lang Factor Method

The Lang Factor approach estimates fixed capital investment by applying an aggregate installation factor of 3.5 to the total purchased equipment cost.

Working capital is subsequently estimated at 5% of fixed capital investment to determine the total capital investment.

The two approaches provide a basis for comparing equipment-specific and aggregate capital cost estimation methods within the same production and financial framework.

## 6. Economic Evaluation

The economic assessment incorporates capital investment, variable and fixed operating expenditures, annual production capacity, and discounted cash flow analysis.

Variable operating costs include feedstock, chemical reagents, process water, electricity, and a specified steam cost allowance. Fixed operating costs include labor, employee benefits, supplies, maintenance, property taxes, insurance, and administration.

A discounted cash flow rate of return model is implemented to estimate the minimum selling price (MSP) required to achieve a target internal rate of return of 15% over a 20-year operating lifetime.

The economic performance of each model is evaluated using:

- Total capital investment (TCI)
- Annual operating cost (AOC)
- Minimum selling price (MSP)
- Net present value (NPV)
- Simple payback period

Additional NPV calculations are performed at reference selling prices of $3.50/kg, $4.25/kg, and $5.00/kg.

## 7. Sensitivity Analysis

A one-at-a-time sensitivity analysis is conducted to evaluate the influence of selected process and economic parameters on the minimum selling price.

Six parameters are examined in each model:

- DSM feedstock price
- Protein extraction efficiency
- Annual labor cost
- Steam price
- Target internal rate of return
- Capital cost estimation factor, represented by the Bare Module factor scale or the Lang Factor

Each parameter is varied independently within its specified bounds while the remaining parameters are held at their baseline values. The minimum selling price is recalculated for each scenario, and the results are ranked and visualized using tornado plots to identify the most influential parameters.

## 8. Summary of Results

### 8.1. Process Performance

Both computational models operate under the same baseline production conditions and yield the following simulated process performance:

- Annual DSM processing capacity: 39,600 tonnes
- SMPI production rate: 1,745.98 kg/h
- Annual SMPI production: 13,828.14 tonnes
- Overall protein recovery: 65.17%
- Protein purity on a dry-weight basis: 99.54%
- Final product moisture: 10%

### 8.2. Bare Module Model

- Purchased equipment cost: $1.854 million
- Fixed capital investment: $5.955 million
- Total capital investment: $6.252 million
- Annual operating cost: $22.541 million
- Minimum selling price: $1.7753/kg
- Simple payback period: 3.94 years

### 8.3. Lang Factor Model

- Purchased equipment cost: $1.854 million
- Fixed capital investment: $6.488 million
- Total capital investment: $6.812 million
- Annual operating cost: $22.557 million
- Minimum selling price: $1.7861/kg
- Simple payback period: 4.03 years

### 8.4. Comparative Findings

Both capital estimation approaches produced comparable economic outcomes, with estimated minimum selling prices below the lowest reference selling price of $3.50/kg. Positive net present values were obtained across the evaluated selling-price scenarios.

The Lang Factor approach produced a higher capital investment estimate and a marginally higher minimum selling price compared with the Bare Module approach.

The findings indicate favorable economic potential for SMPI production under the specified simulation and financial assumptions. However, the results represent preliminary techno-economic estimates and remain subject to industrial process validation, detailed equipment costing, and further market assessment.
