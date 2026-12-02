# Figure gallery

The figures produced by the analysis notebooks. Two of them are the ones prepared
for the paper and are shown first, with the captions as written for it: the N₂O
figure in the main text and the CH₄ figure in its supplement. The remaining
sections show the supporting figures: the same comparison before quality control,
the lag diagnostics, and the comparison in cumulative form. Click any figure to open it full size.

## Figures prepared for the paper

Both are drawn by [notebook 08](../notebooks/08_merged_analyzers_full_year.ipynb)
from the quality-controlled fluxes of
[notebook 05](../notebooks/05_flux_processing_chain.ipynb). The figure labels
`XLAG-N2OX` and `XLAG-CH4X` are placeholders for the numbering of the paper. Each
figure is also saved as a PDF next to the PNG. The numbers behind the captions, with
their confidence intervals, are printed by notebook 08 ("Numbers for the caption").
The thick lines are drawn where a 15-day window holds at least 40 half-hours on at
least 7 days.

![**Figure XLAG-N2OX:** Half-hourly N₂O fluxes in 2021 at the Chamau grassland site
(CH-Cha, Switzerland) and the time lags used in the flux calculations. N₂O was
measured with a quantum cascade laser (QCL, mini-QCLAS, Aerodyne Research Inc., MA,
USA; blue) from 1 Jan until 20 Jul and with a laser spectrometer (LGR, GLA351-N2OM1,
Los Gatos Research, Mountain View, CA, USA; orange) from 22 Jul until 31 Dec. Only
measured, quality-controlled half-hours that pass quality control in all four runs
are shown (QCL n = 2295, LGR n = 1536). Rows: PWB$^{OPT}$, pre-whitening with
block-bootstrap cross-correlation (Vitale et al., 2024; ±10 s window), used as the
reference (a to c, shaded); CM + default, covariance maximisation in a 0 to 10 s
window, where a default lag replaces lags found at the window edge (d to f);
CM$^{CTR}$, the same but constrained to a narrow window (QCL 0.40 to 0.90 s, LGR 1.50
to 3.30 s; g to i); and a constant lag fixed at the default lag (QCL 0.60 s, LGR
1.75 s; j to l). The default lag and the narrow windows were set from an exploratory
wide-window run on the same data, so (g to l) represent a best case in which the lag
is already approximately known. Columns: flux (a) and its difference to PWB$^{OPT}$
(d, g, j) on symmetric log axes, with the 15-day running median of the difference
(thick line), triangles for values outside the axis range, and the sum over the
shown half-hours (Σ, kg N₂O-N ha⁻¹, with % difference to PWB$^{OPT}$); lag used (b,
e, h, k); and the share of those lags per instrument in 0.1 s bins (c, f, i, l).
Vertical lines mark the instrument changeover (dashed), the grassland renewal
(dotted, T) and other management events (purple, letters explained in the legend);
the teal strip marks rain. The equivalent figure for CH₄ is shown in the Supplement
(Fig. XLAG-CH4X).](../figures/08_timelag_comparison_n2o.png){#fig-paper-n2o}

![**Figure XLAG-CH4X:** Half-hourly CH₄ fluxes in 2021 at the Chamau grassland site
(CH-Cha, Switzerland) and the time lags used in the flux calculations. CH₄ was
measured with a quantum cascade laser (QCL, mini-QCLAS, Aerodyne Research Inc., MA,
USA; blue) from 1 Jan until 20 Jul and with a laser spectrometer (LGR, GLA351-N2OM1,
Los Gatos Research, Mountain View, CA, USA; orange) from 22 Jul until 31 Dec. Only
measured, quality-controlled half-hours that pass quality control in all four runs
are shown (QCL n = 1310, LGR n = 703). Rows: PWB$^{OPT}$, pre-whitening with
block-bootstrap cross-correlation (Vitale et al., 2024; ±10 s window), used as the
reference (a to c, shaded); CM + default, covariance maximisation in a 0 to 10 s
window, where a default lag replaces lags found at the window edge (d to f);
CM$^{CTR}$, the same but constrained to a narrow window (QCL 0.45 to 0.90 s, LGR 1.50
to 3.30 s; g to i); and a constant lag fixed at the default lag (QCL 0.65 s, LGR
1.75 s; j to l). The default lag and the narrow windows were set from an exploratory
wide-window run on the same data, so (g to l) represent a best case in which the lag
is already approximately known. Columns: flux (a) and its difference to PWB$^{OPT}$
(d, g, j) on symmetric log axes, with the 15-day running median of the difference
(thick line), triangles for values outside the axis range, and the sum over the
shown half-hours (Σ, g CH₄-C m⁻², with % difference to PWB$^{OPT}$); lag used (b,
e, h, k); and the share of those lags per instrument in 0.1 s bins (c, f, i, l).
Vertical lines mark the instrument changeover (dashed), the grassland renewal
(dotted, T) and other management events (purple, letters explained in the legend);
the teal strip marks rain. The equivalent figure for N₂O is shown in the main text
(Fig. XLAG-N2OX).](../figures/08_timelag_comparison_ch4.png){#fig-paper-ch4}

## The same figure before quality control

Drawn by [notebook 03](../notebooks/03_level1_merged_figures.ipynb) from the merged
Level-1 table of [notebook 02](../notebooks/02_level1_merged_analyzers.ipynb): the
same rows and panels on the EddyPro fluxes before quality control, restricted to the
half-hours with a flux in all four runs. It keeps the half-hours with lags at the
search-window limits that quality control later removes. For the documentation only.

::: {.grid}

::: {.g-col-12 .g-col-md-6}
![N₂O time-lag comparison on Level-1 fluxes, before quality
control.](../figures/03_timelag_comparison_n2o.png){#fig-l1-comparison-n2o
group="l1-comparison"}
:::

::: {.g-col-12 .g-col-md-6}
![CH₄ time-lag comparison on Level-1 fluxes, before quality
control.](../figures/03_timelag_comparison_ch4.png){#fig-l1-comparison-ch4
group="l1-comparison"}
:::

:::

## Time-lag diagnostics of the same data

The merged Level-1 table read along the time lag rather than along time
([supplement to notebook 03](../notebooks/SUPPL_level1_lag_diagnostics.ipynb)),
one figure per gas. Top row: the share of half-hours whose lag left that
version's modal lag by more than 0.5 s, by month and hour of day. Middle row: the
joint distribution of the half-hourly flux and the lag it was computed with.
Bottom row: how often two versions select the same lag, what that means for the
summed flux, and how the flux offset to PWB$^{OPT}$ develops with the distance
between the two lags.

::: {.grid}

::: {.g-col-12 .g-col-md-6}
![N₂O time-lag diagnostics per version: off-mode share by month and hour, joint
density of flux and lag used, and the pairwise lag and budget differences
(Level-1, before quality control).](../figures/suppl_lagdiag_n2o.png){#fig-l1-lagdiag-n2o
group="l1-lagdiag"}
:::

::: {.g-col-12 .g-col-md-6}
![CH₄ time-lag diagnostics per version: off-mode share by month and hour, joint
density of flux and lag used, and the pairwise lag and budget differences
(Level-1, before quality control).](../figures/suppl_lagdiag_ch4.png){#fig-l1-lagdiag-ch4
group="l1-lagdiag"}
:::

:::

## Cumulative Level-1 flux

The flux density distribution and the running budget per version, on the same
Level-1 fluxes ([notebook 04](../notebooks/04_level1_cumulative_fluxes.ipynb)),
one figure per gas, with the QCL campaign on the left and the LGR campaign on the
right.

::: {.grid}

::: {.g-col-12 .g-col-md-6}
![N₂O raw-flux distribution and cumulative budget per version (kg N₂O-N ha⁻¹),
QCL and LGR (Level-1, before quality
control).](../figures/04_cumulative_n2o.png){#fig-l1-cumulative-n2o
group="l1-cumulative"}
:::

::: {.g-col-12 .g-col-md-6}
![CH₄ raw-flux distribution and cumulative budget per version (g CH₄-C m⁻²), QCL
and LGR (Level-1, before quality
control).](../figures/04_cumulative_ch4.png){#fig-l1-cumulative-ch4
group="l1-cumulative"}
:::

:::

## After quality control

The cumulative comparison on the quality-controlled fluxes
([notebook 05](../notebooks/05_flux_processing_chain.ipynb): L2 quality flags, L3.1
storage, L3.2 outlier removal, L3.3 USTAR filtering; `CUT_50` USTAR scenario). How
the difference to PWB$^{OPT}$ depends on the size of the flux is shown on a separate
page, [flux difference by flux magnitude](low-flux-bias.md).

The cumulative comparison
([notebook 09](../notebooks/09_cumulative_qc_fluxes.ipynb)): the flux density
distribution per version above, and the running budget over the half-hours where
every version reports a valid flux below, integrated to a cumulative mass with
each version's total in the legend.

::: {.grid}

::: {.g-col-12 .g-col-md-6}
![N₂O flux distribution and cumulative quality-controlled budget per version
(kg N₂O-N ha⁻¹), QCL and LGR
(CUT_50).](../figures/09_cumulative_cut_50_n2o.png){#fig-qc-cumulative-n2o
group="qc-cumulative"}
:::

::: {.g-col-12 .g-col-md-6}
![CH₄ flux distribution and cumulative quality-controlled budget per version
(g CH₄-C m⁻²), QCL and LGR
(CUT_50).](../figures/09_cumulative_cut_50_ch4.png){#fig-qc-cumulative-ch4
group="qc-cumulative"}
:::

:::
