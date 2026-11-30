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
figure is also saved as a PDF next to the PNG.

![**Figure XLAG-N2OX:** Effect of the time-lag method on half-hourly N₂O fluxes at
the Chamau grassland site (CH-Cha, Switzerland) in 2021. N₂O was measured with a
quantum cascade laser (QCL, mini-QCLAS, Aerodyne Research Inc., MA, USA) from 1 Jan
until 20 Jul and with a laser spectrometer (LGR, GLA351-N2OM1, Los Gatos Research,
Mountain View, CA, USA) from 22 Jul until 31 Dec. Rows: the benchmark, pre-whitening
with block bootstrap and the optimisation rule of Vitale et al. (2024)
(PWB$^{OPT}$; ±10 s window, 99 resamples; shaded, a to c); covariance maximisation
in a 0 to 10 s window with a default lag replacing lags at a window edge (d to f);
covariance maximisation in a narrow window with the same default (CM$^{CTR}$; 0.40
to 0.90 s for QCL, 1.50 to 3.30 s for LGR; g to i); and a constant lag fixed at the
modal lag of a wide-window covariance maximisation of the same data (0.60 s for
QCL, 1.75 s for LGR; j to l). Because the narrow window and the constant lag are
derived from the same data, their agreement with PWB$^{OPT}$ partly holds by
construction. Only measured, quality-controlled fluxes are used (quality flags,
outlier removal, USTAR filtering; no gap-filling), restricted to the half-hours that
pass quality control in all four runs (2295 QCL and 1536 LGR half-hours; 2359 to
2848 and 1607 to 1919 per run). (a) Half-hourly flux and (d, g, j) half-hourly
difference to PWB$^{OPT}$, on symmetric log axes that are linear within
±0.1 nmol m⁻² s⁻¹ (a) and ±0.01 nmol m⁻² s⁻¹ (d, g, j); triangles mark differences
outside the axis range; thick lines show the 15-day running median of the daily
median difference. Σ: measured sum over these half-hours in kg N₂O-N ha⁻¹, with
the difference of the sum to PWB$^{OPT}$; its 95 % confidence interval from a 7-day
block bootstrap is 1.6 to 7.9 % (QCL) and 2.6 to 6.7 % (LGR) for CM + default, 1.1 to
4.3 % and 2.2 to 5.3 % for CM$^{CTR}$, and −0.9 to 0.5 % and −2.5 to −1.6 % for the
constant lag. (b, e, h, k) Time lag of every half-hour, square-root axis. (c, f, i,
l) Share of half-hours per 0.2 s lag bin, log share axis. After quality control,
22 % (QCL) and 19 % (LGR) of the CM + default lags lie more than 0.5 s from the
PWB$^{OPT}$ lag of the same half-hour (46 % and 48 % before), against 0 % and 11 %
for CM$^{CTR}$ and 1 % and 2 % for the constant lag. Faint purple lines: management
events, with letter codes above panel a (explained in the legend); teal strip above:
rain; dashed line: instrument changeover; dotted line: grassland renewal (T). The equivalent figure for CH₄ is shown in the
Supplement (Fig. XLAG-CH4X).](../figures/08_timelag_comparison_n2o.png){#fig-paper-n2o}

![**Figure XLAG-CH4X:** Effect of the time-lag method on half-hourly CH₄ fluxes at
the Chamau grassland site (CH-Cha, Switzerland) in 2021. CH₄ was measured with a
quantum cascade laser (QCL, mini-QCLAS, Aerodyne Research Inc., MA, USA) from 1 Jan
until 20 Jul and with a laser spectrometer (LGR, GLA351-N2OM1, Los Gatos Research,
Mountain View, CA, USA) from 22 Jul until 31 Dec. Rows as in Fig. XLAG-N2OX:
PWB$^{OPT}$ (benchmark, shaded, a to c), CM + default (d to f), CM$^{CTR}$ (0.45 to
0.90 s for QCL, 1.50 to 3.30 s for LGR; g to i) and a constant lag at the modal
wide-window lag of the same data (0.65 s for QCL, 1.75 s for LGR; j to l). Only
measured, quality-controlled fluxes are used, restricted to the half-hours that pass
quality control in all four runs (1310 QCL and 703 LGR half-hours; 1324 to 1594 and
717 to 880 per run). (a) Half-hourly flux and (d, g, j) half-hourly difference to
PWB$^{OPT}$, on symmetric log axes that are linear within ±10 nmol m⁻² s⁻¹ (a) and
±0.1 nmol m⁻² s⁻¹ (d, g, j); triangles mark differences outside the axis range.
Σ: measured sum over these half-hours in kg CH₄-C ha⁻¹, with the difference of the
sum to PWB$^{OPT}$; its 95 % confidence interval from a 7-day block bootstrap is −4.7
to −1.1 % (QCL) and 1.2 to 4.7 % (LGR) for CM + default, 0.5 to 0.8 % and 1.7 to
3.3 % for CM$^{CTR}$, and −0.4 to 0.1 % and 0.1 to 0.7 % for the constant lag.
(b, e, h, k) Time lag of every half-hour, square-root axis. (c, f, i, l) Share of
half-hours per 0.2 s lag bin, log share axis. After quality control, 37 % (QCL) and
42 % (LGR) of the CM + default lags lie more than 0.5 s from the PWB$^{OPT}$ lag of the
same half-hour (52 % and 57 % before), against 0 % and 17 % for CM$^{CTR}$ and 0 %
and 2 % for the constant lag. Running medians, event lines, letter codes and rain
strip as in Fig. XLAG-N2OX.](../figures/08_timelag_comparison_ch4.png){#fig-paper-ch4}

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
