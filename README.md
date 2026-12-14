# Pivotal-Strategic-Retirements
Strategic Retirement When It Counts: An Empirical Analysis of the Interaction Between Pivotality and Departure on U.S. State Supreme Courts
1. Files:
Curry, Todd A., and Mark S. Hurwitz. 2016a. “Replication Data for: Strategic Retirements of Elected and Appointed Justices: A Hazard Model Approach.” Data set. Harvard Dataverse. https://doi.org/10.7910/dvn/88fiar.
  Appointmentdata.dta
  Appointmentmodel.do
Pivotality Variable:
  pivotalityvariable.xlsx
R Script: finalRscript

3. Software
  R version: 4.6.1 (2026-06-24)
  Packages: survival 3.8.13, readxl 1.6.0, dplyr 1.2.1, ggplot 4.0.5
4. How to run:
- Place all files and data in a single folder
- In R, set the working directory to the folder
- Open the coding script and run it from top to bottom
4. Check key results:
  nrow(d)                  1565 justice-years
  sum(d$event)             84 retirements
  sum(d$pivotal)           348 pivotal rows
  (hazard ratio, 95% interval):
    model_baseline agreement                1.56  (0.96 to 2.52)
    model_h1 agreement x pivotal (H1)       1.03  (0.34 to 3.06), p = .96
    model_h1_robustness agreement x pivotal 1.11  (0.33 to 3.75), p = .87
    model_h2 three-way term (H2)            0.13  (0.016 to 1.07), p = .058
    model_replication, agreement x time     coefficient 0.0224, robust SE 0.0125
                                            (published: .022, SE .013)
