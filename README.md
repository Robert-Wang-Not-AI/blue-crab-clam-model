# Can Eating Invasive Blue Crabs Help Protect Clam Farms in Italy’s Po Delta?

Imperial College London · DESE71019 Modelling and Simulation

**Higher demand could help surviving Manila clams recover if it leads to sustained additional crab fishing.** Selling more of the existing catch leaves both modelled populations unchanged because fishers already remove every crab they catch. In the additional fishing scenario (S2), harvesting intensity rises from 0.10 to 0.50. Clam biomass initially falls by 7.87%, returns to its starting level at scaled time 2.259 and then approaches a positive equilibrium.

The notebook explores this mechanism for the Sacca di Goro lagoon using illustrative parameters. It does not estimate how fishers respond to demand or predict farm revenue. Setting a local harvesting target would require field data on growth, predation and fishing.

[Run the notebook](#run-the-notebook) · [Interactive plot](#interactive-plot) · [Generated figures](#generated-figures) · [Model](#model) · [Expected results](#expected-results) · [Numerical verification](#numerical-verification)

## Run the notebook

1. Download [BlueCrab_Clam_Model.nb](./BlueCrab_Clam_Model.nb) to a writable folder. The notebook was tested in Wolfram Mathematica 15.0.1 on 64-bit Windows. It requires no external data files or additional packages.
2. Open the saved notebook with a fresh kernel and choose **Evaluation → Evaluate Notebook**. The seven export cells use `NotebookDirectory[]` to save the [figure PDFs](#generated-figures) in the same folder as the notebook. **Running the exports again overwrites files with the same names.**
3. Compare the outputs with the [expected results](#expected-results). Simulation times and scaled biomasses are dimensionless. The solver benchmark reports elapsed time in milliseconds.

### Run selected sections

First evaluate the cell defining `solvePair` and `pairAt` under **Coupled Blue Crab–Clam Model → Numerical Simulation**. Then follow the sequence for the output you want.

| Output | Subsections to evaluate in order |
| --- | --- |
| Figures 3 and 4 | Finish the coupled **Numerical Simulation** subsection, then run **Phase Plane and Nullcline Analysis**. Figure 4 uses `highPair` from the preceding subsection. |
| Figures 5 and 6, cumulative harvest and recovery target | Run **Intervention Scenarios and the Recovery Threshold** from top to bottom. Figure 6 reuses the colours from Figure 5. The recovery target uses `d3UpRoot` and `d3EndY`. |
| Figure 7 and solver benchmark | Under **Sensitivity, Numerical Verification and Model Behaviour**, run **Ensemble Design and Solver Check**, then **Predation, Starting Biomass and Recovery**, then **Accuracy and Computational Cost**. |
| Interactive plot | Run **Ensemble Design and Solver Check** to define `d4Solve`, `d4Base` and `d4Eq`, then evaluate the `Manipulate` cell under **Interactive Exploration and Model Behaviour**. |

## Interactive plot

Find **Interactive Exploration and Model Behaviour** near the end of the notebook. The upper slider sets $100\eta$ (harvesting intensity) and the lower slider sets $100x_0$ (initial crab biomass). Predation pressure stays at $\alpha=1$. Release either slider to update the blue curve showing clam biomass. The grey dotted line marks the initial biomass and the green dashed line marks the equilibrium. The vertical scale adjusts automatically.

| Upper slider | Lower slider | $y(60)$ | Equilibrium $y$ | What to look for |
| ---: | ---: | ---: | ---: | --- |
| 32 | 90 | 0.0133775 | 0.02 | The default trajectory dips, then crosses the grey line. |
| 31 | 90 | 0.0085665 | 0.01 | The reference lines coincide. The trajectory remains below them at time 60. |
| 50 | 90 | 0.199985 | 0.20 | The trajectory approaches the S2 equilibrium by time 60. |

To isolate the effect of starting crab biomass, keep the upper slider at **32** and move the lower slider from **70** to **110**. The equilibrium stays at 0.02 while $y(60)$ falls from 0.01520 to 0.01195.

## Generated figures

| Figure | What it shows | Generated file |
| --- | --- | --- |
| 1 | Crab biomass with and without harvesting | `Day1_Crab_Baseline.pdf` |
| 2 | Exchange of stability in the crab-only model | `Day1_Crab_Bifurcation.pdf` |
| 3 | Crab and clam trajectories on either side of the persistence threshold | `Day2_Crab_Clam_TimeSeries.pdf` |
| 4 | Nullclines and three trajectories under Scenario B | `Day2_Crab_Clam_PhasePlane.pdf` |
| 5 | Clam biomass under S0, S1 and S2, including a close-up of the first three time units | `Day3_Interventions.pdf` |
| 6 | Equilibria and simulated clam biomass at time 60 across 57 harvesting intensities | `Day3_Recovery_Threshold.pdf` |
| 7 | Effects of predation pressure on final clam biomass and of initial crab biomass on return time | `Day4_Sensitivity.pdf` |

## Model

Crab biomass $B$ and clam biomass $C$ are scaled by their respective carrying capacities, $x=B/K_B$ and $y=C/K_C$. Scaled time is $\tau=r_Bt$, where $r_B$ is the intrinsic crab growth rate. The crab carrying capacity $K_B$ reflects resources available in the absence of clams. Feeding on clams provides an additional gain.

$$
\frac{dx}{d\tau}=x(1-\eta-x+\gamma y), \qquad
\frac{dy}{d\tau}=y[\rho(1-y)-\delta-\alpha x].
$$

Crab harvesting intensity $\eta=h_B/r_B$ is the ratio of the harvesting rate to the intrinsic growth rate. A value of 0.30 therefore cannot be interpreted as a 30% annual catch quota. The baseline parameters are the growth-rate ratio $\rho=0.8$, scaled clam harvesting rate $\delta=0.1$, predation pressure $\alpha=1$ and crab biomass gain coefficient $\gamma=0.2$. The sensitivity analysis varies $\alpha$ independently while holding $\gamma$ fixed.

## Expected results

### 1. Check the crab-only baseline

With $y(0)=0$, clams remain absent and the crab equation reduces to $dx/d\tau=x(1-\eta-x)$. The equilibrium branches in Figure 2 exchange stability at $\eta=1$. At that point $dx/d\tau=-x^2$, so positive crab biomass gradually approaches zero.

Both runs in Figure 1 start at $x(0)=0.2$. The last column compares the coupled solution with the stored single-species result at $\tau=20$.

| $\eta$ | Initial crab slope | Baseline $x(20)$ | Long-run $x$ | Absolute difference |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.16 | 0.999999992 | 1 | 1.995 × 10⁻¹¹ |
| 0.4 | 0.08 | 0.599992627 | 0.6 | 6.478 × 10⁻¹¹ |

Clam biomass was zero at all 201 sampling times in both runs.

### 2. Test whether a small clam population can persist

For $0\leq\eta<1$, the crab-only equilibrium is $(1-\eta,0)$. The limiting growth rate per unit clam biomass there is

$$
\lambda_C=\rho-\delta-\alpha(1-\eta).
$$

With the baseline parameters, $\lambda_C=\eta-0.30$. At this crab density a sufficiently small clam population grows when $0.30<\eta<1$. Figure 3 starts each run at $x(0)=1-\eta$ with a small surviving clam population, $y(0)=0.01$. The table gives the actual initial clam slope at this positive biomass.

| Scenario | $\eta$ | $x(0)$ | $y'(0)$ | $x(60)$ | $y(60)$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 0.10 | 0.90 | −0.00208 | 0.90000002 | 5.85 × 10⁻⁸ |
| B | 0.50 | 0.50 | +0.00192 | 0.53999747 | 0.19999273 |

In A, clam biomass approaches zero. In B, both populations approach the stable node $(0.54,0.20)$, with Jacobian eigenvalues approximately $-0.4704$ and $-0.2296$. Figure 4 shows convergence from $(0.50,0.01)$, $(0.70,0.30)$ and $(0.40,0.25)$.

### 3. Separate sales from removals

Figure 5 starts all three interventions at $(x_0,y_0)=(0.90,0.01)$. If fishers sell a fraction $s$ of their catch, sales occur at rate $s\eta x$. The population equations use the full removal rate $\eta x$.

| Scenario | Share sold | $\eta$ | $x(60)$ | $y(60)$ | Minimum $y$ | Time of minimum | First return |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| S0 · Baseline | $s_0$ | 0.10 | 0.90000002 | 5.85 × 10⁻⁸ | 5.85 × 10⁻⁸ | 60 | NR |
| S1 · Higher sales share | $s_1$ | 0.10 | 0.90000002 | 5.85 × 10⁻⁸ | 5.85 × 10⁻⁸ | 60 | NR |
| S2 · Additional harvesting | $s_1$ | 0.50 | 0.53999484 | 0.19998517 | 0.00921296 | 0.94424 | 2.25934 |

**S0 and S1** differ only in the share sold, with $0\leq s_0<s_1\leq1$. The two solutions agree to numerical precision at all 601 sampling times. Clam biomass declines throughout the interval. NR means no upward return to 0.01 by time 60.

**S2** assumes that increased demand sustains additional fishing. Raising $\eta$ changes $x'(0)$ from 0.0018 to −0.3582, while $y'(0)=-0.00208$ in all three interventions. Clams initially decline because predation eases only as crab biomass falls. Scenario B uses the same harvesting intensity as S2 but starts with fewer crabs, so clams grow immediately.

The notebook locates the S2 minimum and first upward return by bisecting the intervals $[0,2]$ and $[2,3]$ respectively, with 36 iterations each. Integrating $\eta x$ over 60 scaled time units gives cumulative catches of 5.40098 in S0 and 16.10477 in S2, in units of $K_B$. A fivefold increase in intensity yields 2.982 times the catch as crab biomass declines.

### 4. Compare persistence with recovery by time 60

Figure 6 uses the intervention initial conditions. The sweep combines increments of 0.02 over $[0,0.90]$ with increments of 0.005 over $[0.28,0.35]$, giving 57 distinct intensities. For $\alpha=1$, the positive coexistence branch in this sweep has $y^\ast=\eta-0.30$ above the persistence threshold.

| $\eta$ | Simulated $y(60)$ | Equilibrium $y$ | Interpretation |
| ---: | ---: | ---: | --- |
| 0.300 | 0.0052980 | 0 | The branches meet at the transcritical bifurcation. |
| 0.310 | 0.0085665 | 0.010 | Equilibrium equals the starting biomass, but the endpoint is 14.3% lower. |
| 0.315 | 0.0107570 | 0.015 | The endpoint exceeds the starting biomass. |
| 0.320 | 0.0133775 | 0.020 | Clams have recovered and are still below equilibrium. |

**The time horizon matters.** Solving $y(60)=0.01$ with 16 bisections on $[0.310,0.315]$ gives $\eta\approx0.31338$, with an absolute residual of about $1.59\times10^{-8}$ at the unrounded estimate. This value depends on the initial biomasses and the time allowed for recovery.

### 5. Test sensitivity to predation and initial crab biomass

Figure 7 draws on 50 deterministic simulations. Each intensity is tested at five values of $\alpha$ from 0.8 to 1.2 and five values of $x_0$ from 0.7 to 1.1, both in increments of 0.1. All runs start at $y_0=0.01$. The counts cover the full grid. The endpoint columns fix $x_0=0.90$ and the return times fix $\alpha=1$. These counts do not estimate recovery probabilities in the field.

| $\eta$ | Cases with $y(60)>y_0$ | $y(60)$ at $\alpha=1.0$ | $y(60)$ at $\alpha=1.1$ | Return time at $x_0=0.70$ | Return time at $x_0=1.10$ |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0.32 | 15 of 25 | 0.013378 | 0.00035843 | 1.891 | 40.319 |
| 0.50 | 25 of 25 | 0.199985 | 0.146753 | 0.120 | 3.620 |

- **Panel (a)** fixes $x_0=0.90$ and shows $y(60)$ on a logarithmic scale. Increasing $\alpha$ from 1.0 to 1.1 raises the persistence threshold $\eta_{\mathrm{crit}}=1-0.7/\alpha$ from 0.300 to 0.364. At $\eta=0.32$ this reverses the recovery prediction.
- **Panel (b)** fixes $\alpha=1$ and measures the first upward return to $y_0$ after a decline. The notebook checks for sign changes every 0.01 time units, excludes the initial equality and refines each crossing with 32 bisections. The same increase in starting crab biomass delays recovery by 38.43 time units at $\eta=0.32$ and 3.50 at $\eta=0.50$.

## Numerical verification

The coupled model uses `NDSolveValue`. Solver settings below follow the order `{WorkingPrecision, AccuracyGoal, PrecisionGoal}`. The benchmark fixes $\alpha=1$ and $(x_0,y_0)=(0.90,0.01)$. The two coupled solvers, `solvePair` and `d4Solve`, agreed for S2 at all 601 sampling times to the reported precision.

$E_x$ and $E_y$ are the maximum absolute differences from a `{50, 24, 22}` reference at those sampling times. Tightening the reference to `{60, 30, 28}` changed each biomass by less than $1.3\times10^{-11}$ at every sample.

| $\eta$ | Solver settings | $E_x$ | $E_y$ | Internal steps | Median ms per solve |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0.32 | Relaxed `{30, 8, 8}` | 4.29 × 10⁻⁸ | 1.25 × 10⁻⁸ | 108 | 5.25 |
| 0.32 | Baseline `{30, 14, 12}` | 3.81 × 10⁻⁹ | 4.17 × 10⁻¹¹ | 236 | 11.12 |
| 0.50 | Relaxed `{30, 8, 8}` | 4.53 × 10⁻⁸ | 4.44 × 10⁻⁸ | 134 | 6.62 |
| 0.50 | Baseline `{30, 14, 12}` | 2.60 × 10⁻⁹ | 1.08 × 10⁻⁹ | 292 | 13.21 |

All four runs gave $y(60)>0.01$. The notebook samples both biomasses every 0.1 time units. `StepMonitor` counts the solver’s adaptive integration steps separately. After a warm-up, `AbsoluteTiming` measures five batches of five solves, excluding step monitoring, plotting and error calculations. Each time above is the median of the five batch means in the saved notebook run. Runtimes vary with hardware and system load.

**Accuracy and cost.** The baseline settings reduced $E_y$ by factors of about 300 and 41 at $\eta=0.32$ and $0.50$ respectively, at roughly twice the runtime. With fixed system size, precision and bounded work per step, integration cost scales as $O(N)$ for $N$ steps. Adaptive step costs vary, so these four measurements alone cannot establish a general scaling law.

**Numerical stability.** For forward Euler to damp both linearised modes at $(0.54,0.20)$, each eigenvalue $\lambda_i$ must satisfy $\lvert 1+h\lambda_i\rvert<1$, giving a critical step size of approximately 4.25156. The largest magnitude is 0.541 at $h=2$ and 1.352 at $h=5$. This restriction applies to the local forward Euler test.

**Long-term behaviour.** The Dulac multiplier $1/(xy)$ gives a weighted divergence of $-1/y-0.8/x<0$ for positive biomasses. The Bendixson–Dulac criterion excludes periodic orbits there. The Poincaré–Bendixson theorem also rules out chaotic attractors for the bounded trajectories of this smooth, planar autonomous system. Seasonal forcing and immigration lie outside the model.

### Reproduce the key checks

After evaluating the full notebook, run these expressions in separate input cells. The first returns the sweep size, S2 minimum time, first return time, cumulative catch ratio and finite-time estimate.

```wolfram
{Length[d3Scan], N[{d3MinTime, d3Return, d3H2/d3H0, d3Q60}, 7]}
```

The expected result, rounded to seven significant figures, is `{57, {0.9442377, 2.259338, 2.981825, 0.3133753}}`.

The second checks the ensemble dimensions, recovery counts and completeness of the ten event records. The last three values give the S2 minimum time, minimum biomass and first return time.

```wolfram
{Dimensions[d4Ends], d4Counts, FreeQ[d4Slice, _Missing], N[d4Slice[[2, 3]], 7]}
```

The expected result, rounded to seven significant figures, is `{{2, 5, 5}, {15, 25}, True, {0.9442377, 0.009212962, 2.259338}}`.

## Evidence and scope

- [BlueDiversity (2026), Table 4, p. 33](https://www.italy-croatia.eu/documents/7575380/26575724/BlueDiversity_Deliverable_2.4.1_Commercial_plan_for_Blue_Crab_exploitation_V1.0.pdf/2645bbd4-9c23-fbe4-1b0f-601296e8f333?t=1781279631603#page=33) reports 50,306 kg sold out of 1,187,590 kg recorded in the Goro and Comacchio area in 2025. Fishers sold about 4.24% of the recorded catch. Estimating $\eta$ also requires information on crab biomass and growth.
- [MASAF (21 April 2026)](https://www.masaf.gov.it/flex/cm/pages/ServeBLOB.php/L/IT/IDPagina/24519) reports catch and sales for Veneto and Emilia-Romagna from April to November 2025. These figures cover a wider area and a different time period.
- Danby, J.M.A. (1997). *Computer Modeling: From Sports to Spaceflight, from Order to Chaos*. Willmann-Bell, Chapter 6, §§6.1, 6.3–6.4, pp. 99, 102 and 107. The model combines mass-action predation, proportional harvesting and logistic growth.
- Strogatz, S.H. (2018). *Nonlinear Dynamics and Chaos: With Applications to Physics, Biology, Chemistry, and Engineering*. 2nd edn. CRC Press, §§7.2–7.3. These sections cover the Bendixson–Dulac criterion and the Poincaré–Bendixson theorem.
