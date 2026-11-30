# Flux difference by flux magnitude

The main comparison figure reports the difference of each time-lag variant to
PWB$^{OPT}$ as a single number per campaign: the difference of the measured sum.
That number is dominated by the weeks with the largest fluxes, because they carry
most of the summed flux. A difference that matters when the flux is small, and
therefore for background fluxes and emission factors, does not show in it. This page
looks at the difference separately for weeks of small, medium and large flux.

## How the figure is made

The figure is drawn by the
[supplementary notebook](../notebooks/SUPPL_qc_lowflux_bias.ipynb) and uses the
same data as the main comparison figure:

- quality-controlled fluxes after the flux processing chain (USTAR scenario
  `CUT_50`), measured values only, no gap-filling;
- only half-hours that pass quality control in all four runs (PWB$^{OPT}$,
  CM + default, CM$^{CTR}$, constant lag), so every variant is compared on the same
  records.

Per instrument, the weeks are split into three classes of equal size by the
magnitude of their mean reference flux (small, medium, large). The magnitude is
used rather than the signed value, so a week of strong uptake counts as a large
flux, not a small one. The notebook lists the range of weekly means in each class.
For each class the figure shows the mean half-hourly difference to PWB$^{OPT}$ in
flux units, with a 95 % confidence interval from resampling whole weeks. The
difference is shown in flux units rather than in percent because the summed
reference flux of the small class is close to zero for N₂O, which makes a
percentage unstable; the notebook lists the percentages in a table for completeness.

![Mean difference of the half-hourly quality-controlled flux to PWB$^{OPT}$
(variant minus PWB$^{OPT}$) in weeks of small, medium and large reference flux
magnitude (terciles of the absolute weekly mean, per instrument), for N₂O (top) and
CH₄ (bottom). Blue: QCL, 1 Jan to 20 Jul; orange: LGR, 22 Jul to 31 Dec. Bars: 95 %
confidence interval from resampling whole weeks. Only half-hours that pass quality
control in all four runs are used.](../figures/suppl_lowflux_bias.png){#fig-lowflux-bias}

## Reading the figure

A difference that stays at a similar level across the three classes is an offset in
flux units. Measured against the flux itself, such an offset is small in weeks of
large flux and large in weeks of small flux, so the relative effect grows as the
magnitude of the flux shrinks.

## Related diagnostics

How the flux difference follows from the lag a variant picks is shown in the
[Level-1 lag diagnostics](../notebooks/SUPPL_level1_lag_diagnostics.ipynb): their
bottom row plots the flux offset to PWB$^{OPT}$ against the distance between the two
lags. Those diagnostics use the Level-1 fluxes before quality control, so they
include the half-hours with lags at the search-window limits that quality control
later removes.
