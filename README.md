# DHIS2 ANC4 Screening

Machine Learning Screening for Potential ANC4 Over-Reporting in DHIS2

Research software accompanying the MSc thesis *Machine Learning Screening Model for Potential Over-Reporting in Antenatal Care Routine Data at Jimma University Medical Center*.

**Author:** Isse Abdallah Mohamoud  
**Institution:** Jimma University, Department of Information Science  
**Year:** 2026

## Purpose

The workflow evaluates controlled ANC4 inflation and prioritizes monthly reports for source-document verification. It uses XGBoost and six comparator methods, chronological hold-out evaluation, purged blocked five-fold cross-validation, within-fold ranking, uncertainty and sensitivity analyses, and feature-importance analysis.

The experimental labels represent simulated inflation, not independently verified historical reporting errors. Screening scores are not calibrated probabilities of actual errors. Source-register verification and prospective validation are required before operational use. The primary perturbation pools were derived from the full historical descriptive series, including held-out months; this is a limitation of the experimental design.

## Run the notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IsseHayatu/DHIS2-ANC4-Screening/blob/main/DHIS2_ANC4_Screening.ipynb)

1. Open `DHIS2_ANC4_Screening.ipynb` in Google Colab with a CPU runtime.
2. Run the environment setup and import cells.
3. Upload `synthetic_anc_data.csv` when Step 03 prompts for a file (or use the bundled CSV from the notebook working directory). Alternatively, provide an authorized original export. For CSV input, the required columns are `Period_EC`, `ANC1`, and `Reported_ANC4`. The workflow is tailored to the study's Ethiopian calendar reporting structure.
4. Execute the remaining steps and review the outputs. Thesis reference comparisons are not applicable to the synthetic demonstration; exact numerical reproduction requires the authorized original data and matching software environment.

## Demonstration dataset

`synthetic_anc_data.csv` contains 60 fictional monthly rows (59 complete pairs and one intentionally missing ANC4 value). Counts were independently generated with a fixed pseudorandom seed, without reading or sampling hospital data. The file preserves the expected column schema and calendar layout only. It is not evidence of hospital performance, does not reproduce the study findings, and is not a de-identified version of the actual dataset. The demonstration input and notebook syntax were checked; the complete 22-step demonstration run has not been verified.

## Data access and privacy

The hospital dataset, reconstructed historical records, month-level reference rankings, generated output archives, and fitted model files are not included. Do not commit data or generated outputs containing institutional records without written authorization. Aggregate reference metrics remain in the notebook's reproducibility checks. This public-oriented code copy was not rerun after removing the embedded data and month-level reference checks; the original research notebook remains unchanged.

## Citation

Mohamoud, I. A. (2026). *Machine Learning Screening Model for Potential Over-Reporting in Antenatal Care Routine Data at Jimma University Medical Center* [MSc thesis, Jimma University]. Companion research notebook: DHIS2 ANC4 Screening.
