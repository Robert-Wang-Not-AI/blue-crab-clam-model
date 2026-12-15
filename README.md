# Can Eating Invasive Blue Crabs Help Protect Clam Farms in Italy’s Po Delta?

Imperial College London · DESE71019 Modelling and Simulation

Selling more of an existing catch removes no additional blue crabs from the lagoon. If demand leads fishers to remove more crabs, can Manila clams recover while crabs remain present? This notebook uses a single-species baseline and a coupled predator–prey model to estimate the harvesting threshold for recovery.

## Run the notebook

1. Save [BlueCrab_Clam_Model.nb](./BlueCrab_Clam_Model.nb) in a writable folder. The notebook was developed in Wolfram Mathematica 15.0 on Windows and needs no external data files.
2. Start a fresh kernel and select **Evaluation → Evaluate Notebook**. To run just the coupled model, evaluate **Coupled Blue Crab–Clam Model** from the start of that section. Run **Numerical Simulation** before **Phase Plane and Nullcline Analysis** so that `solvePair`, `pairAt` and `highPair` are defined.
3. Compare the results with the checks below. The four export cells save PDFs alongside the notebook using `NotebookDirectory[]`. Running them again overwrites files with the same names.

| Figure | What it shows | Generated file |
| --- | --- | --- |
| 1 | Crab biomass with and without harvesting | `Day1_Crab_Baseline.pdf` |
| 2 | Exchange of stability in the crab-only model | `Day1_Crab_Bifurcation.pdf` |
| 3 | Crab and clam trajectories on either side of the recovery threshold | `Day2_Crab_Clam_TimeSeries.pdf` |
| 4 | Nullclines and three trajectories under Scenario B | `Day2_Crab_Clam_PhasePlane.pdf` |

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

## Evidence and scope

- [BlueDiversity (2026), Table 4, p. 33](https://www.italy-croatia.eu/documents/7575380/26575724/BlueDiversity_Deliverable_2.4.1_Commercial_plan_for_Blue_Crab_exploitation_V1.0.pdf/2645bbd4-9c23-fbe4-1b0f-601296e8f333?t=1781279631603#page=33) reports 50,306 kg sold out of 1,187,590 kg recorded in the Goro and Comacchio area in 2025. Fishers sold about 4.24% of the recorded catch. Estimating $\eta$ also requires information on crab biomass and growth.
- [MASAF (21 April 2026)](https://www.masaf.gov.it/flex/cm/pages/ServeBLOB.php/L/IT/IDPagina/24519) reports catch and sales for Veneto and Emilia-Romagna from April to November 2025. These figures cover a wider area and a different time period.
- Danby, J.M.A. (1997). *Computer Modeling: From Sports to Spaceflight, from Order to Chaos*. Willmann-Bell, Chapter 6, §§6.1, 6.3–6.4, pp. 99, 102 and 107. The model combines mass-action predation, proportional harvesting and logistic growth.
