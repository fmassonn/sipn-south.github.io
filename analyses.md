# Analyses

## 2026-2027 forecasting season

SIPN South organizes the 10th forecasting season of its  history.

We warmly thank the following groups for contributing a forecast this year:

| # | Contributor name | Short name (in figures) | Ensemble size  | Initialization date* | Forecast reception date   | Diagnostics provided        | Forecasting method                        |
|---|------------------|-------------------------|----------------|----------------------|---------------------------|-----------------------------|-------------------------------------------|
| X | Sandra Barreira  | Barreira-SHN            | 6              | 30 November 2026     | 4th December 2026         | SIA+SIC                     |  A knowledge-based, rule-driven predictive system for sea ice field evolution, based on inductive logical learning from historical spatial patterns. |
| X | NASA GMAO        | gmao                    | 1              | 27 November 2026     | 5 December 2026           | SIA                         |  The NASA GMAO S2S forecast system uses a weakly-coupled atmosphere/ocean data assimilation for a staggered initialization. The forecast here is the ensemble mean of perturbed ensemble members initialized through the month of November. The model configuration is as follows. GEOS-S2S-3 model (https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2023JC020039). Atmosphere: Goddard Earth Observing System model (GEOS), version 9.3.3p2 (modified for the coupled model); GMAO analysis for instrument teams (GEOS-IT: atmospheric analysis). Ocean: GFDL Modular Ocean Model version 5 (MOM5); modified version of the Los Alamos Community Ice CodE version 4.1 (CICE4.1); initialized with the NRT version of GEOS-S2S-3 ODAS. The model is initialized with re-analyzed atmospheric fields and an ocean data assimilation system that incorporates available observations, OSTIA sst and sea ice concentrations (currently corresponding to OSI-408-a).|
| X | SYSU/SML         | SYSU/SML-MLM            | 1              | 30 November 2026     |  7 December 2026          | SIA+rSIA+SIC                | The multivariate linear Markov model is a statistical model that combines principal component analysis and linear Markov model together, it can identify the large scale atmospheric and oceanic variability through principal component analysis and make linear Markov predictions based on its results (Chen and Yuan, 2004). To make predictions, first we extract time and space components from the data matrix, and we use the linear Markov model to predict the target time component, which will be multiplied with space component to make a final prediction. In this prediction, we use the parameters used in Chen and Yuan (2004), including sea ice concentration (SIC), surface air temperature (SAT), sea level pressure (SLP), zonal and meridional surface winds, 300-hPa geopotential height, and zonal and meridional winds at the 300-hPa.
| X | SYSU/SML         | SYSU/SML-KNN            | 1              |30 November 2026      | 7 December 2026           | SIA+rSIA+SIC                | Machine learning algorithm kNN (k-Nearest Neighbors) is used in this prediction. The principle is to find the k nearest neighbors of the input variables from the training data set and the prediction is the weighted mean of the kNN. We considered the sea ice concentration (SIC) as the training data. At the same time the library comprises additional available training labeled samples selected in the same and adjacent date as the target date. We first compute the distance and pattern correlation between the unlabeled samples and labeled samples in the library. Then we sort the library in descending order based on the pattern correlation between fields to get the prediction. Last the SIC is obtained by point-by-point calculation and weighting according to the distance. |
| X | SYSU/SML         | SYSU/SLM-IceSteer       | 1              | 30 November 2026      |. 7 December 2026.        | SIA+rSIA+SIC                | IceSteer, a lead-time-conditioned deep-learning model for seasonal Antarctic sea ice concentration (SIC) prediction, is used in this forecast. IceSteer employs a lead-conditioned spatiotemporal attention framework that directly maps historical sea ice states to target forecast horizons through a shared network (Chen et al., 2026). Specifically, IceSteer comprises three major modules: a spatial patch encoder, a lead-conditioned spatiotemporal processor with Query-guided Temporal Attention (QGTA), and a gated skip-connection decoder. The spatial patch encoder embeds historical SIC fields into patch- and latent-resolution representations while preserving temporal structure. The spatiotemporal processor factorizes attention along the temporal and spatial dimensions and modulates each block using learned lead-time embeddings via adaptive layer normalization, capturing both sea ice persistence and basin-scale spatial dependencies. QGTA then applies lead-specific queries to weight and aggregate the historical states for each target horizon. The decoder reconstructs the predicted SIC fields by combining upsampled latent forecast features with patch-resolution readouts through a gated residual skip connection, preserving spatial detail along the ice edge. The NSIDC-0051/0803 SIC datasets are used in this experiment. Records from January 1979 to December 2025 are assigned to the training set, enabling IceSteer to incorporate long-term variability alongside recent Antarctic sea ice conditions. Furthermore, IceSteer adopts a lead-conditioned direct multi-lead forecasting approach, generating predictions for specified lead times from a unified model. Therefore, we use the Antarctic SIC sequence from December 2025 to November 2026 as input data to generate the deterministic Antarctic SIC forecasts from December 2026 to June 2027.|

| 5 | Climatological forecast | climatology      | 30 |           | 30 | 28 February 2026 |  22 December 2026        | SIA+rSIA+SIC                |  Statistical; This is a 30-member ensemble forecast consisting in the 30 observed realizations of the 30 previous years|


*Initialization date is defined as the date of the last information used to generate the forecast

## 2025-2026 forecasting season

SIPN South organizes the 9th forecasting season of its young history.

Due to the cessation of the production of the OSI-401-b and NSIDC-0081 products (due itself to the planned decommissionning of SSMI sensors), the analyses from this forecasting season will rely on [OSI-408](https://osi-saf.eumetsat.int/products/osi-408), as well as the [NSIDC-0803](https://nsidc.org/data/nsidc-0803/versions/2) AMSR-based products. 

We warmly thank the following groups for contributing a forecast this year:

| # | Contributor name | Short name (in figures) | Forecasting method              | Ensemble size  | Initialization date* | Forecast reception date   | Diagnostics provided        |
|---|------------------|-------------------------|---------------------------------|----------------|---------------------|-----------------------------|-----------------------------|
| 1 | AWI              | AWI-CPS                 | Dynamical model                 | 30             | 30th November 2025  |  10th December 2025         | SIA+rSIA+SIC+SIV            |
| 2 | BCCR             | BCCR                    | Dynamical model                 | 60             | 1st December 2025   |  22nd December 2025         | SIA+rSIA                    |
| 3 | BSC              | BSC                     | Dynamical model                 | 50             | 1st November 2025   |  13th January 2026          | SIA+rSIA+SIC+SIV            |
| 4 | CMCC             | cmcc                    | Dynamical model                 | 50             | 1st  November 2025  |  10th December 2025         | SIA+rSIA+SIC                |
| 5 | Climatological forecast | climatology      | Statistical; ensemble of all 30 previous years | 30 | 28 February 2025 |  18th December 2025         | SIA+rSIA+SIC                |
| 6 | ECMWF            | ecmwf                   | Dynamical model                 | 51             | 1st December 2025   |  22nd December 2025         | SIA+rSIA                    |
| 7 | GFDL             | gfdl                    | Dynamical model                 | 30             | 1st December 2025   |  6th February 2026          | SIA+rSIA+SIC                |
| 8 | IOCAS            | IOCAS-SIPnet            | Statistical model               | 5              | 1st  December 2025  |  12th December 2025         | SIA+rSIA+SIC                |
| 9 | Lamont           | Lamont                  | Statistical model               | 1              | 30th November 2025  |  10th December 2025         | SIA+rSIA+SIC (interpolated) |
| 10 | Meier (NSIDC)    | Meier-NSIDC             | Statistical model               | 1              | 1st  December 2025  |  23 December 2025           | SIA                         |
| 11 | Met Office       | MetOffice               | Dynamical model                 | 42             | 30th November 2025 |  2nd December 2025          | SIA+rSIA+SIC                |
| 12| SYSU/SML         | SYSU/SML-ConvLSTM       | Statistical model               | 1              | 1st  December 2025  |  8th December 2025          | SIA                         |
| 13| SYSU/SML         | SYSU/SML-MLM            | Statistical model               | 1              | 1st  December 2025  |  8th December 2025          | SIA+rSIA+SIC                |
| 14| SYSU/SML         | SYSU/SML-KNN            | Statistical model               | 1              | 1st  December 2025  |  8th December 2025          | SIA+rSIA+SIC                |
| 15| UCLouvain        | ucl                     | Dynamical model (ocean-sea ice) | 10             | 1st of December 2025|  15th December 2025         | SIA+rSIA+SIC+SIV            |

*Initialization date is defined as the date of the last information used to generate the forecast

<img src="/sipn-south.github.io//pics/2025-2026/fig2_paper.png"  width="1000"/>

### 2025-2026 post-season verification graphs

With 3.24 million km², February mean Southern Ocean sea ice extent was near climatological levels. This year's value represents a marked rebound compared to 2025.
<img src="/sipn-south.github.io//pics//2025-2026/figTimeSeries.png"  width="1000"/>


The SIPN South ensemble produced forecast sea ice extents that lie within the climatological distribution, and the group forecast matched the observations well in summer. The discrepancy is more clear in the late spring/early summer season where an overestimation takes place in several groups.
<img src="/sipn-south.github.io//pics//2025-2026/fig1.png"  width="1000"/>
<img src="/sipn-south.github.io//pics//2025-2026/fig2.png"  width="1000"/>

To quantify the relationship between bias and ensemble spread, we use the Continuous Rank Probability Score as in [Massonnet et al. (2023)](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2023.1148899/full). The CRPS is a convenient metric because it penalizes forecasts that are either biased (high or low) or excessively spread out. According to the definition, a CRPS of zero is obtained for a perfect forecast with the mass of the distribution concentrated at the verifying observation value. An interesting feature of this year's forecast is that the group ensemble ranks in the top 5 of the submissions, along with the climatological forecast.

<img src="/sipn-south.github.io//pics//2025-2026/CRPS.png"  width="30%"/>
