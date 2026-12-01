# Original embedded figures

Extracted directly from saved notebook outputs, without plotting or recomputation. Cell indices are zero-based.

[figure_01.png](figure_01.png) — cell 12

**Figure 1.** Selecting the bistability threshold. (a) Agreement between a threshold on $Q = h/t$ and the snap-through actually observed in the simulations, as the threshold is swept; the only value marked is the adopted $Q \geq 3.2$, which lies on the plateau of the curve and classifies the dataset with no false positives. (b) The design space in $Q$ and $\lambda$, with the designs whose simulated force reverses shown in dark red. Reversal requires a high pre-bend ratio or high slenderness, which is why a few very slender designs reverse below the threshold.

[figure_02.png](figure_02.png) — cell 16

**Figure 2.** Force-displacement behaviour of all 70 designs. (a) The designs that snap through, whose reaction force reverses sign. (b) The designs that do not. (c) The same curves with both axes normalised, by the apex pre-bend $h$ and by each curve's own peak force: the family collapses onto two shapes, which is the empirical justification for working in dimensionless variables.

[figure_03.png](figure_03.png) — cell 23

**Figure 3.** Correlation structure of the design parameters. (a) Pearson coefficients, measuring linear association. (b) Spearman rank coefficients, measuring monotonic association. (c) Variance inflation factors; all are near unity, so no input is redundant and no feature is dropped anywhere in this study.

[figure_04.png](figure_04.png) — cell 42

**Figure 4.** The train / validation / test split at the design level. (a) The split in the two groups that govern the response, with the hull anchors circled; these hold the extreme value of a design parameter and are placed in training so that the test set measures interpolation. (b) The same split in the drive and width ratios. (c) The dimensionless force-displacement curves, coloured by set.

[figure_05.png](figure_05.png) — cell 53

**Figure 5.** Why unregularised least squares fails, and why the failure is numerical before it is statistical. (a) Condition number of the design matrix against polynomial degree; the dashed line is $1/\varepsilon_{\mathrm{mach}}$, and the degree at which the matrix first crosses it is read from the data rather than asserted. (b) Absolute correlation between design-matrix columns at degree 3: the collinearity is manufactured by the polynomial basis itself, not inherited from the design parameters, which Step 1.7 showed to be nearly independent. Underfitting and overfitting are deliberately not diagnosed here; that requires the conditioning to be controlled first, and is done in Step 3.6.

[figure_06.png](figure_06.png) — cell 60

**Figure 6.** Joint optimisation of the two polynomial tuning parameters. (a) Validation RMSE over the full degree-$\alpha$ grid, with the selected point circled. (b) Degree optimisation, training and validation at the best $\alpha$ for each degree. (c) $\alpha$ optimisation, one curve per degree with the selected degree highlighted. The optimum is interior in both parameters, so the search range was wide enough.

[figure_07.png](figure_07.png) — cell 64

**Figure 7.** Underfitting and overfitting, with the numerical failure removed. (a) Validation RMSE against degree for unregularised least squares and for ridge at the best $\alpha$ of each degree, with ridge training error for reference. The unregularised curve blows up because the solve is ill-conditioned; the ridge curve, whose conditioning is bounded by $\alpha$, shows the genuine underfit-then-overfit shape. (b) The generalisation gap, validation over training RMSE, which is what actually diagnoses overfitting: a high degree alone does not. (c) The three regimes drawn on one held-out design.

[cell_072_output_00.png](cell_072_output_00.png) — cell 72



[figure_10.png](figure_10.png) — cell 82

**Figure 10.** Levenberg-Marquardt refinement of the constants inside one expression tree. (a) Cost against residual evaluation; the spikes are rejected steps, after which the damping parameter is raised. (b) The same history as RMSE. (c) Each constant's trajectory on a symlog axis: the structure is held fixed and only the numbers move, with the first constant settling near the displacement at which the snap-through dip occurs.

[figure_11.png](figure_11.png) — cell 94

**Figure 11.** Optimisation and selection for symbolic regression. (a) Node-cap optimisation: validation RMSE for the two caps, with the selected one in green. (b) The one-standard-error rule — the shaded band is one standard error above the best validation score, and the simplest candidate inside it is selected. (c) The pooled Pareto front of training loss against expression size.

[figure_13.png](figure_13.png) — cell 102

**Figure 13.** The discovered expression drawn as a tree. Purple nodes are operators, orange nodes are terminals (inputs or constants). The complete model is $\bar F = \Delta\,(a\,g + b)$, where $g$ is this tree and the leading $\Delta$ is the envelope that enforces the boundary condition.

[figure_14.png](figure_14.png) — cell 107

**Figure 14.** Predictions of both constrained models on the held-out designs. (a) Predicted against simulated dimensionless force, with the identity line. (b) Residuals against imposed displacement, showing no systematic trend for either model. (c) Residual distributions, both centred on zero.

[figure_15.png](figure_15.png) — cell 109

**Figure 15.** Every held-out design: ANSYS simulation (grey points) against the constrained polynomial and the constrained symbolic model. Panel titles give each design's bistability number and slenderness, and mark those that snap through.

[figure_16.png](figure_16.png) — cell 115

**Figure 16.** Per-design prediction error against the three governing groups: Force-displacement response of all seven independent test actuators. Each panel shows the ANSYS reference (points), the first-kind (solid), second-kind (dashed) and tensile (dotted) branches of the analytical solution, and the predictions of the constrained polynomial and constrained symbolic models. Panel titles give the design number, length and stability category, $Q = h/t$, $\lambda = L/t$ and the applied voltage. Axes are dimensionless; the FEA force is that of one V-beam (the exported two-beam force divided by 2) and no curve is shifted or otherwise rescaled.

[figure_17.png](figure_17.png) — cell 121

**Figure 17.** Force and tangent stiffness for the test designs whose simulated force reverses. The lower row is the derivative of the upper one; where $\bar K = \partial\bar F/\partial\Delta$ falls below zero the response has negative stiffness, which is the signature of snap-through. A predicted sign change is evidence of force reversal, not a proof of bistability, which would require an energy criterion.

[figure_18.png](figure_18.png) — cell 127

**Figure 18.** slenderness, bistability number and normalised drive. Error is expressed as a percentage of each design's own peak force, so designs of very different stiffness can be compared directly.

[figure_19.png](figure_19.png) — cell 131

**Figure 19.** Behaviour beyond the sampled displacement range. Grey curves are the simulations; the shaded region lies past the largest simulated displacement. Axes are clipped to four times the largest simulated force. There is no ground truth in the shaded region, so what is assessed is whether each model remains physically admissible.

[figure_20.png](figure_20.png) — cell 136

**Figure 20.** Extrapolation beyond the convex hull of the design parameters. (a) Both models refitted on the interior designs only, scored inside the hull and on the seven hull anchors held out. (b) Per-anchor error, identifying which extreme designs are hardest; design 28, which holds the maximum of two parameters simultaneously, dominates for both models.

[figure_21.png](figure_21.png) — cell 142

**Figure 21.** Accuracy against complexity for the two constrained models. (a) The full trade-off curve for each: polynomial degrees 1-7, and the symbolic Pareto front. Circles mark the selected models. (b) RMSE on all three splits. (c) The selected models placed on a common complexity axis, with the caveat of Step 5.6 that coefficients and expression nodes are not interchangeable units.

[figure_22.png](figure_22.png) — cell 148

**Figure 22.** Which model is easier to work with, by category. Each criterion of the Step 6.2 table is assigned to the model it favours. The polynomial wins almost everything about building and fitting the model; the symbolic expression wins almost everything about using the result afterwards; on scientific quality the two are close.
