# Can Eating Invasive Blue Crabs Help Protect Clam Farms in Italy’s Po Delta?

Imperial College London · DESE71019 Modelling and Simulation

This first model asks how sustained harvesting changes the biomass of Atlantic blue crabs in a lagoon. Selling more of the existing catch leaves removals unchanged. The model tests what happens when fishers increase removals. Assessing Manila clam recovery will require a second equation for clam biomass.

## Reproduce the baseline

1. Download `BlueCrab_Clam_Model.nb` and save it in a writable folder. The original notebook was created in Wolfram 15.0 on Windows.
2. Open the notebook in Mathematica. Start with a fresh kernel and evaluate the input cells in order from the top. The model uses no external data files.
3. Check the two values at the end of the simulation against the table below. The final export cells write `Day1_Crab_Baseline.pdf` and `Day1_Crab_Bifurcation.pdf` to the notebook folder. Running those cells again replaces the two PDFs.

## Model and checks

Crab biomass $B$ grows logistically up to carrying capacity $K$ in the absence of fishing. Harvesting removes biomass at rate $hB$. Both $h$ and the intrinsic growth rate $r$ have units of inverse years.

$$
\frac{dB}{dt}=rB\left(1-\frac{B}{K}\right)-hB.
$$

With $x=B/K$, $\tau=rt$ and $\eta=h/r$, the equation becomes $dx/d\tau=x(1-\eta-x)$. The two scenarios use illustrative parameter values. Both start at $x(0)=0.2$.

| Scenario | Relative intensity $h/r$ | Initial slope | $x(20)$, rounded | Long-run $x$ |
| --- | ---: | ---: | ---: | ---: |
| No harvesting | 0 | 0.16 | 0.999999992 | 1 |
| Proportional harvesting | 0.4 | 0.08 | 0.599992627 | 0.6 |

Figure 1 shows the two trajectories. For the harvested case, growth still exceeds removals at the initial biomass. The rates balance at 60% of carrying capacity.

Figure 2 shows how the equilibria exchange stability at $\eta=1$. At the threshold the governing equation reduces to $dx/d\tau=-x^2$, so positive biomass approaches zero gradually. Negative equilibrium values have no ecological interpretation.

## Evidence and scope

- [BlueDiversity (2026), Table 4, p. 33](https://www.italy-croatia.eu/documents/7575380/26575724/BlueDiversity_Deliverable_2.4.1_Commercial_plan_for_Blue_Crab_exploitation_V1.0.pdf/2645bbd4-9c23-fbe4-1b0f-601296e8f333?t=1781279631603#page=33) reports 50,306 kg sold out of 1,187,590 kg recorded in the Goro and Comacchio area in 2025. This gives the fraction of catch sold. The records alone cannot determine $h/r$.
- [MASAF (21 April 2026)](https://www.masaf.gov.it/flex/cm/pages/ServeBLOB.php/L/IT/IDPagina/24519) reports catch and sales for Veneto and Emilia-Romagna from April to November 2025. These figures cover a wider area and a different time period.
- Danby, J.M.A. (1997). *Computer Modeling: From Sports to Spaceflight, from Order to Chaos*. Willmann-Bell, Chapter 6, §§6.3–6.4, pp. 102 and 107. The baseline combines proportional harvesting and logistic growth.

