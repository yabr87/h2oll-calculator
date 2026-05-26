# H2OLL ROI Calculator

HTML/JS prototype for embedding in Webflow. Logic is sourced from `v4_ May11_ROI Calculator for the webpage.xlsx`.

**Workflow:** edit and test in `calculator.html` → copy final HTML+scripts into Webflow.

---

## Slider Inputs & IDs

| Label | Input ID | Display ID | Notes |
|---|---|---|---|
| Daily water need | `water-need` | `water-need-value` | changes with unit |
| Bottled water cost | `water-cost` | `water-cost-value` | changes with unit |
| Electricity cost | `electricity-cost` | `electricity-cost-value` | |
| CAPEX for 1,000 L/day | `capex-1000-liter-day` | `capex-1000-liter-day-value` | |

**Liter ranges:** water-need 1000–10000 step 1000 · water-cost $0.05–$2.00 step $0.05 · electricity $0–$2 step $0.01 · CAPEX $50k–$200k step $1k

**Gallon ranges:** water-need 250–2500 step 250 · water-cost $0.25–$10 step $0.05

## Output IDs

| Label | ID |
|---|---|
| Current annual water cost | `current-annual-water-cost` |
| Annual H2OLL production cost | `h2oll-annual-water-cost` |
| H2OLL cost per liter/gallon | `h2oll-cost-per-liter` |
| Payback period | `payback-period` |
| IRR Equity | `irr-equity` |
| Net cashflow / year | `net-cashflow` |
| Annual production | `annual-production` |

---

## Constants (JS variables, easy to change)

| Variable | Value | Source |
|---|---|---|
| `SYSTEM_LIFESPAN_YEARS` | 10 | J10 |
| `ANNUAL_OM_COST_USD` | 5000 | J13 |
| `ENERGY_CONSUMPTION_KWH_PER_LITER` | 0.4 | J14 |
| `GALLON_TO_LITER` | 3.78541 | conversion |

---

## Calculation Flow (mirrors Excel)

**Step 1 — normalize inputs to liters**
```
dailyNeedLiters   = gallon ? D8 × 3.78541 : D8        // J8
waterCostPerLiter = gallon ? D9 / 3.78541 : D9        // J9
```

**Step 2 — annual production & scale**
```
annualProduction = dailyNeedLiters × 365              // F25
scaleK           = dailyNeedLiters / 1000
totalCapex       = CAPEX_per_1000L × scaleK           // I19 (positive)
```

**Step 3 — cost per liter breakdown**
```
investmentCost/L = totalCapex / (annualProduction × lifespan)   // J15
energyCost/L     = electricity × 0.4                            // J16
omCost/L         = 5000 / annualProduction                      // J17
h2ollCost/L      = J15 + J16 + J17                             // D22
```

**Step 4 — outputs**
```
currentAnnualCost   = annualProduction × waterCostPerLiter       // B22
h2ollAnnualCost     = annualProduction × h2ollCost/L             // C22
netCashflow/year    = (waterCost/L - h2ollCost/L + J15) × annualProduction  // E25
payback             = totalCapex / netCashflow                   // E22
IRR                 = IRR([-totalCapex, cashflow×10])            // F22
```
> J15 added back in E25 because CAPEX is already in year-0 outflow.

**IRR** uses bisection (range −99.99% to +200%). Returns `NaN` → shows `N/A` if no solution exists.

> **Why bisection, not Newton-Raphson:** IRR can be negative when annual cashflow is positive but the total over 10 years never recovers the initial investment (e.g. cashflow=$5,950 × 10 = $59,500 < $100,000 CAPEX). Newton-Raphson starts at +10% and overshoots badly when the true root is at −8%, causing numerical divergence and absurd results. Bisection is slower but always converges to the correct root.

---

## Verification (defaults: 1000 L/day, $0.15/L, $0.10/kWh, CAPEX $100k)

| Output | Expected |
|---|---|
| H2OLL cost/L | $0.08 |
| Current annual cost | $54,750 |
| H2OLL annual cost | $29,600 |
| Net cashflow | $35,150 |
| Payback | 2.8 years |
| IRR | 33% |
| Annual production | 365,000 L |
