# Dataset and Supporting Data for Spatial Response Analysis Along Disturbance-Associated Gradients

## Study description

This repository contains the data and supporting calculations for the
study:

"Quantifying site-specific structural and functional response distances
along disturbance-associated gradients using a power-based model in arid
rangelands."

Field data were collected along spatial gradients extending from three
disturbance centers in central Iran: one wildlife watering point and two
livestock camps. The sampling gradients extended from each disturbance
center to a maximum distance of 1,000 m.

The repository contains raw field measurements, processed vegetation and
soil indicators, weighted composite indices, nonlinear model outputs,
and a separate workbook documenting the sensitivity analysis.

The three disturbance centers represent individual case-study gradients,
not replicated experimental treatments. Distance from a disturbance
center is used as a spatial indicator of potential disturbance exposure
and is not a direct measurement of grazing intensity.

## Repository contents and organization

The main data folder is:

`Threshold limits/`

It contains three folders corresponding to the disturbance centers:

-   `Livestock Camp1/`
-   `Livestock Camp2/`
-   `Watering Point/`

Within each disturbance-center folder, the data are organized into soil
and vegetation subfolders.

### Soil data

The soil subfolder contains a workbook following this naming pattern:

`Soil data-modeled - [Center name] threshold limits.xlsx`

These workbooks contain soil measurements, processed variables, and
model calculations for the relevant disturbance center. Soil indicators
include:

-   Soil organic matter (SOM)
-   Total nitrogen (TN)
-   Mean weight diameter of water-stable aggregates (MWD)
-   Saturated hydraulic conductivity (Ks)
-   Macropore characteristic length (λc)

### Vegetation data

The vegetation (`VEG`) subfolder contains two workbooks following these
naming patterns:

-   `RICHNESS Index - [Center name] - modeled & threshold limits.xlsx`
-   `VEGETATION COVER - [Center name] - modeled & threshold limits.xlsx`

The richness workbooks contain species-richness observations, the
cover-based Margalef (R1) and Menhinick (R2) indices, and associated
model calculations.

The vegetation-cover workbooks contain total vegetation cover and cover
of vegetation functional groups, including annuals, perennial forbs,
perennial grasses, and shrubs, together with processed variables and
model calculations.

The Excel workbooks separate raw observations, processed variables, and
model outputs into worksheets.

### Sensitivity analysis

The file `Dirksen model-sensitivity analysis.xlsx` contains the
sensitivity analysis calculations for the three model parameters. It
includes three worksheets:

-   `D0`: sensitivity analysis for the parameter D0.
-   `D50`: sensitivity analysis for the parameter D50.
-   `p`: sensitivity analysis for the slope parameter p.

For each worksheet, predicted normalized responses are calculated for
the reference parameter values and for scenarios in which the parameter
under examination is decreased or increased by 10%, while the other
model parameters are held at their reference values. Relative
sensitivity coefficients are calculated from the differences between the
perturbed and reference predicted responses. The workbook also reports
mean sensitivity values across the evaluated distances.

This sensitivity analysis examines how specified changes in individual
parameter values affect model predictions. It does not provide
confidence intervals or standard errors and should not be interpreted as
a formal statistical assessment of parameter uncertainty.

## Variable definitions and units

  -----------------------------------------------------------------------
  Variable                Description             Unit
  ----------------------- ----------------------- -----------------------
  Distance                Distance from the       m
                          disturbance center      

  Center                  Disturbance-center      ---
                          category (wildlife      
                          watering point or       
                          livestock camp)         

  Total_cover             Total vegetation cover  \%

  SOM                     Soil organic matter     \%

  TN                      Total nitrogen          \%

  MWD                     Mean weight diameter of mm
                          water-stable aggregates 

  Ks                      Saturated hydraulic     cm h⁻¹
                          conductivity            

  λc                      Macropore               As reported in the
                          characteristic length   corresponding data
                                                  workbook

  R1                      Cover-based Margalef    ---
                          index                   

  R2                      Cover-based Menhinick   ---
                          index                   

  CV                      Coefficient of          ---
                          variation               

  wi                      Indicator weight        ---
                          derived from the        
                          coefficient of          
                          variation               

  Ym                      Dimensionless weighted  ---
                          composite index         

  D0                      Distance at which the   m
                          fitted normalized       
                          response reaches 1 and  
                          enters the upper        
                          plateau                 

  D50                     Distance at which the   m
                          fitted normalized       
                          response equals 0.5     

  p                       Model parameter         ---
                          controlling the         
                          steepness of the fitted 
                          response curve          

  SSE                     Sum of squared errors   ---
  -----------------------------------------------------------------------

The R1 and R2 indices in this dataset are calculated using the
cover-based formulations described in the manuscript. They should
therefore not be confused with the conventional abundance-based
formulations of the Margalef and Menhinick indices.

## Data processing and modelling summary

Vegetation and soil indicators were standardized and integrated using a
coefficient-of-variation (CV)-based weighting procedure. Indicator
weights (wi) were derived from their relative coefficients of variation,
and the standardized indicators were combined to calculate dimensionless
weighted composite indices (Ym).

A power-based nonlinear function was fitted to the composite response
data to characterize spatial response patterns along each
disturbance-associated gradient. Model parameters were estimated by
nonlinear optimization using Microsoft Excel Solver. The model outputs
include D0, D50, p, and the sum of squared errors (SSE). Definitions and
interpretation of these parameters are provided above and in the
associated manuscript.

The sensitivity analysis workbook documents the calculations used to
examine the effects of ±10% changes in D0, D50, and p on the predicted
normalized response.

## Software

The model calculations and sensitivity analysis are provided in
Microsoft Excel workbooks. Microsoft Excel or compatible spreadsheet
software capable of opening `.xlsx` files is required to inspect the
workbooks and their formulas. Model fitting was performed using
Microsoft Excel Solver, as described in the manuscript.

## Interpretation and limitations

The three disturbance centers are individual case-study gradients and do
not constitute replicated treatments. The estimated D0 and D50 values
are model-derived spatial response parameters. They are not, by
themselves, evidence of confirmed ecological thresholds, complete
ecosystem recovery, or universal management boundaries. The outermost
sampling locations were not independently verified as undisturbed
reference sites.

Spatial autocorrelation among neighboring observations was not
explicitly assessed or incorporated into the model-fitting procedure.
Formal confidence intervals and standard errors for the fitted
parameters were also not calculated. These limitations should be
considered when interpreting model fit and parameter estimates.

## Contact

Hossein Bashari\
Isfahan University of Technology, Iran\
Email: hbashari@iut.ac.ir
