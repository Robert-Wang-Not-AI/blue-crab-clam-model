# Can Eating Invasive Blue Crabs Help Protect Clam Farms in Italy’s Po Delta?

Imperial College London · DESE71019 Modelling and Simulation

Selling a larger share of the same catch left both populations unchanged in the model. When crab harvesting intensity rose from 0.1 to 0.5, Manila clam biomass fell by 7.87% before returning to its starting level at scaled time 2.259. Both species then approached a stable coexistence equilibrium.

Scenario S2 assumes that higher demand leads to sustained additional fishing. The model does not estimate how fishers respond to demand or predict farm revenue.

## Run the notebook

1. Save [BlueCrab_Clam_Model.nb](./BlueCrab_Clam_Model.nb) in a writable folder. The notebook was developed in Wolfram Mathematica 15.0 on Windows and needs no external data files.
2. Start a fresh kernel and choose **Evaluation → Evaluate Notebook**. The six export cells use `NotebookDirectory[]` to save the PDFs listed below beside the notebook. Re-running these cells overwrites files with the same names.
3. Check the results against the tables below. All times and biomasses are dimensionless.

To run only the interventions, first evaluate the cell defining `solvePair` and `pairAt` under **Coupled Blue Crab–Clam Model → Numerical Simulation**. Then run **Intervention Scenarios and the Recovery Threshold** from top to bottom. Figure 6 reuses the colours from Figure 5. **Finite-Time Recovery Target** uses `d3UpRoot` from the initial recovery analysis and `d3EndY` from the parameter sweep.

For Figure 4, run the full coupled **Numerical Simulation** subsection before **Phase Plane and Nullcline Analysis** to define `highPair`.

### Generated figures

| Figure | What it shows | Generated file |
| --- | --- | --- |
| 1 | Crab biomass with and without harvesting | `Day1_Crab_Baseline.pdf` |
| 2 | Exchange of stability in the crab-only model | `Day1_Crab_Bifurcation.pdf` |
| 3 | Crab and clam trajectories on either side of the recovery threshold | `Day2_Crab_Clam_TimeSeries.pdf` |
| 4 | Nullclines and three trajectories under Scenario B | `Day2_Crab_Clam_PhasePlane.pdf` |
| 5 | Clam biomass under S0, S1 and S2, with an enlarged view of the first three time units | `Day3_Interventions.pdf` |
| 6 | Equilibrium branches and simulated clam biomass at time 60 across 57 harvesting intensities | `Day3_Recovery_Threshold.pdf` |

## Model

Crab and clam biomasses are scaled by their respective carrying capacities, $x=B/K_B$ and $y=C/K_C$. Time is scaled as $\tau=r_Bt$. The crab carrying capacity $K_B$ represents the resources available in the absence of clams. Eating clams provides an additional gain.

$$
\frac{dx}{d\tau}=x(1-\eta-x+\gamma y), \qquad
\frac{dy}{d\tau}=y[\rho(1-y)-\delta-\alpha x].
$$

The coupled model uses `NDSolveValue` with `WorkingPrecision -> 30`, `AccuracyGoal -> 14` and `PrecisionGoal -> 12`.

The crab harvesting intensity $\eta=h_B/r_B$ varies between runs. The other dimensionless parameters are the growth-rate ratio $\rho=0.8$, clam harvesting rate $\delta=0.1$, predation intensity $\alpha=1$ and crab biomass gain coefficient $\gamma=0.2$. These illustrative values have not been fitted to Po Delta field data.

## Expected results

### 1. Recover the single-species baseline

With $y(0)=0$, clams remain absent and the crab equation reduces to $dx/d\tau=x(1-\eta-x)$. The baseline equilibria exchange stability at $\eta=1$ (Figure 2). At this threshold, $dx/d\tau=-x^2$ and crab biomass gradually approaches zero. Both runs start at $x(0)=0.2$.

| Crab harvesting intensity | Initial crab slope | Baseline $x(20)$ | Long-run $x$ | Absolute difference at time 20 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.16 | 0.999999992 | 1 | 1.995 × 10⁻¹¹ |
| 0.4 | 0.08 | 0.599992627 | 0.6 | 6.478 × 10⁻¹¹ |

The last column compares the coupled solution at $\tau=20$ with the saved, unrounded baseline output. In both runs, clam biomass was zero at all 201 sample times.

### 2. Test recovery from low clam biomass

At the crab-only equilibrium $x=1-\eta$ for $0\leq\eta<1$, the limiting growth rate per unit clam biomass is

$$
\lambda_C=\rho-\delta-\alpha(1-\eta)=\eta-0.3.
$$

With these parameters, a sufficiently small surviving clam population can grow for $0.3<\eta<1$ at the corresponding crab-only equilibrium. Figure 3 tests the threshold by setting $x(0)=1-\eta$ and $y(0)=0.01$. The initial crab biomass therefore differs between runs. The table gives the actual initial clam slope and both biomasses at $\tau=60$.

| Scenario | $\eta$ | $x(0)$ | $y'(0)$ | $x(60)$ | $y(60)$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 0.1 | 0.90 | −0.00208 | 0.90000002 | 5.85 × 10⁻⁸ |
| B | 0.5 | 0.50 | +0.00192 | 0.53999747 | 0.19999273 |

In A, clam biomass approaches zero. In B, the two species approach the stable node $(0.54,0.20)$, with Jacobian eigenvalues approximately $-0.4704$ and $-0.2296$. Figure 4 checks convergence from $(0.50,0.01)$, $(0.70,0.30)$ and $(0.40,0.25)$. Its nullclines and marked equilibrium are specific to Scenario B.

To inspect the final state of Scenario B after evaluating the coupled model, run

```wolfram
pairAt[solvePair[1/2, 1/2, 1/100, 60], 60]
```

### 3. Separate sales from removals (Figure 5 and Table 2)

All three interventions start from $(x(0),y(0))=(0.90,0.01)$ and run to $\tau=60$. All captured crabs leave the lagoon. If fishers sell a fraction $s$ of the catch, the removal rate is $\eta x$ and the sales rate is $s\eta x$. Only the removal rate enters the population equations.

| Scenario | Share sold | $\eta$ | $x(60)$ | $y(60)$ | Minimum $y$ | Time of minimum | First return |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| S0 · Baseline | $s_0$ | 0.1 | 0.90000002 | 5.85 × 10⁻⁸ | 5.85 × 10⁻⁸ | 60 | NR |
| S1 · Higher sales share | $s_1$ | 0.1 | 0.90000002 | 5.85 × 10⁻⁸ | 5.85 × 10⁻⁸ | 60 | NR |
| S2 · Additional harvesting | $s_1$ | 0.5 | 0.53999484 | 0.19998517 | 0.00921296 | 0.94424 | 2.25934 |

**S0 and S1.** The share sold increases from $s_0$ to $s_1$ with $0\leq s_0<s_1\leq 1$. The notebook solves the same initial value problem twice. The maximum absolute difference for each species was zero to numerical precision across 601 samples spaced 0.1 time units apart. Clam biomass declined throughout the interval. The minimum occurred at its endpoint. NR means no upward return to 0.01 by time 60.

**S1 and S2.** At the same initial biomasses, raising $\eta$ changed $x'(0)$ from 0.0018 to −0.3582. All three interventions shared $y'(0)=-0.00208$. In S2, predation pressure eased only as crab biomass fell. Scenario B used the same harvesting intensity as S2 but started with fewer crabs, so clams grew immediately.

**Timing.** For S2, the minimum occurs when $y'/y=0.7-0.8y-x$ crosses zero upwards. The first upward crossing of $y=0.01$ after this minimum defines the return time. After checking signs at intervals of 0.01, the notebook uses 36 bisection iterations on $[0,2]$ and $[2,3]$, respectively.

**Cumulative harvest.** Integrating $\eta x$ over the 60 time units with `NIntegrate` gives 5.40098 in S0 and 16.10477 in S2, in units of $K_B$. Five times the harvesting intensity yielded 2.982 times the cumulative catch because fewer crabs remained available for later capture.

### 4. Compare equilibrium with recovery by time 60 (Figure 6)

The sweep uses the same initial biomasses as S0–S2. It combines steps of 0.02 from 0 to 0.90 with steps of 0.005 from 0.28 to 0.35. Removing duplicates leaves 57 intensities. Solid and dashed blue lines show stable and unstable equilibria, respectively. Orange points show simulated endpoints.

| $\eta$ | Simulated $y(60)$ | Equilibrium $y$ | Interpretation |
| ---: | ---: | ---: | --- |
| 0.300 | 0.0052980 | 0 | The crab-only and coexistence branches exchange stability here. |
| 0.310 | 0.0085665 | 0.010 | Equilibrium equals the initial biomass, but the endpoint is 14.3% lower. |
| 0.315 | 0.0107570 | 0.015 | The endpoint exceeds the initial biomass. |
| 0.320 | 0.0133775 | 0.020 | Clam biomass has recovered but remains below equilibrium. |

For $0.30<\eta\leq0.90$, the stable coexistence branch has $y^{\ast}=\eta-0.30$. The transcritical bifurcation at $\eta=0.30$ marks the change in sign of the per capita growth rate of rare clams at the crab-only equilibrium.

**Finite-time target.** Solving $y(60)=0.01$ by 16 bisection iterations on $[0.310,0.315]$ gives $\eta\approx0.31338$. The unrounded estimate gives $y(60)\approx0.00999998414$, with an absolute residual of about $1.59\times10^{-8}$. This estimate depends on the starting biomasses and the time allowed for recovery.

After evaluating the intervention section, run this check for the number of intensities, the times of minimum biomass and first return, the cumulative harvest ratio and the finite-time estimate.

```wolfram
{Length[d3Scan], N[{d3MinTime, d3Return, d3H2/d3H0, d3Q60}, 7]}
```

Expected values are approximately `{57, {0.9442377, 2.259338, 2.981825, 0.3133753}}`.

## Evidence and scope

- [BlueDiversity (2026), Table 4, p. 33](https://www.italy-croatia.eu/documents/7575380/26575724/BlueDiversity_Deliverable_2.4.1_Commercial_plan_for_Blue_Crab_exploitation_V1.0.pdf/2645bbd4-9c23-fbe4-1b0f-601296e8f333?t=1781279631603#page=33) reports 50,306 kg sold out of 1,187,590 kg recorded in the Goro and Comacchio area in 2025. Fishers sold about 4.24% of the recorded catch. Estimating $\eta$ also requires information on crab biomass and growth.
- [MASAF (21 April 2026)](https://www.masaf.gov.it/flex/cm/pages/ServeBLOB.php/L/IT/IDPagina/24519) reports catch and sales for Veneto and Emilia-Romagna from April to November 2025. These figures cover a wider area and a different time period.
- Danby, J.M.A. (1997). *Computer Modeling: From Sports to Spaceflight, from Order to Chaos*. Willmann-Bell, Chapter 6, §§6.1, 6.3–6.4, pp. 99, 102 and 107. The model combines mass-action predation, proportional harvesting and logistic growth.
