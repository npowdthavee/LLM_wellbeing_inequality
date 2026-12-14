# Evaluating Second-Moment Fidelity in Synthetic Survey Data: Evidence from Large Language Models

Replication code for **Evaluating Second-Moment Fidelity in Synthetic Survey Data: Evidence from Large Language Models**.

The study develops an evaluation of second-moment fidelity in synthetic survey data that separates the level of within-group dispersion from its shape across groups. It combines source-specific normalized dispersion profiles, paired country-cluster inference, and supervised point-prediction benchmarks motivated by the law of total variance. The empirical application compares observed life satisfaction for 93,901 World Values Survey (WVS) Wave 7 respondents with predictions from six LLMs. OLS and Lasso trained on the same respondent information serve as diagnostic reference models, not as an identification strategy for the contribution of observed characteristics.

## Preregistration

The main study was preregistered on 21 September 2026 at 22:35 Pacific Time, following technical pilots but before full-sample prediction collection began:

https://aspredicted.org/sf62bj.pdf

The original registration specified mean and dispersion comparisons, a directional hypothesis of greater proportional compression at lower incomes (a flatter normalized gradient), dispersion ratios, distributional tails, unconditional quantile regressions, income-specific MAE against the human income-group median, CV and Gini robustness, and RIF/Oaxaca analyses.

The analysis hierarchy was finalized on 23 September after prediction collection for the first five models but before substantive inspection of their results. The later plan specified normalization by the weighted average of within-income SDs and a nondirectional global Wald test of full-profile equality. The normalized linear slope contrast is a summary. Empirical quantiles replace the originally planned unconditional quantile regressions. See Supplementary Appendix B and Notebook 8.

A separately preregistered Claude Sonnet 5 mechanism experiment (15 October 2026) is available at:

https://aspredicted.org/5hg8ba.pdf

The original mechanism registration specified linear raw-SD gradients for the counterfactual income sweep and income ablation. Normalization and sampling weights were additional methodological decisions. Notebook 6 reports both normalized and raw-SD results. Mean-slope inference, quadratic curvature, endpoint-to-minimum ratio, and Gemini and DeepSeek income-ablation replications are additional analyses.

Additional country-structure and weighting checks, country-level gradient fidelity, generalisation beyond income, OLS/Lasso benchmarks, paired LLM-minus-OLS and LLM-minus-Lasso slope contrasts (Section 4.3; Table S10), pooled accuracy measures (as distinct from the originally specified income-specific MAE comparison), flat-profile RMSD and Iraq-exclusion sensitivity are later supporting or exploratory analyses. Variance and IQR are additional descriptive inequality measures. The new paired benchmark contrasts are explicitly exploratory and were not preregistered.

## Data

The study uses **World Values Survey Wave 7, version 6.0.0** data (Haerpfer et al., 2024; https://doi.org/10.14281/18241.24). The WVS data are not redistributed in this repository. They can be obtained from the World Values Survey:

https://www.worldvaluessurvey.org/WVSDocumentationWV7.jsp

The final common analysis sample contains **93,901 respondents from 66 countries and territories** with valid responses for life satisfaction (Q49) and household income group (Q288).

The main outcome is life satisfaction (Q49), measured from 1 (completely dissatisfied) to 10 (completely satisfied). Household income position (Q288) ranges from 1 (lowest income group) to 10 (highest income group within the respondent's country).

## LLMs

Technical pilots began on 20 September 2026. Full-sample prediction collection began after the original preregistration, and predictions for the first five models had been collected by 23 September. The sequence is established by the author's firsthand confirmation; the exact start timestamp has not been independently verified from API logs. Six models were used:

- GPT-5.6 Luna
- Claude Sonnet 5
- Gemini 3.8 Flash
- DeepSeek V4.1 Flash
- Qwen 3.7 Plus
- Gemma 4 31B

Each model received the same respondent profile and was asked to predict the respondent's life satisfaction on the WVS 1-10 scale. The notebooks record the exact model identifiers, prompts, API endpoints, and output-audit information used for the study.

## Repository structure

### `1_WVS_prepare.ipynb`

Prepares the WVS Wave 7 data, constructs respondent profiles, defines the common analysis sample, and creates the input file used for LLM prediction. Happiness and life satisfaction are excluded. The actual profiles contain up to 21 survey variables and country, as documented in Supplementary Appendix A. The original preparation code retrieves survey items by their original Q names. Twenty-five additional candidate items were stored under P-suffixed names (e.g. Q47P) in the inverted source CSV and were therefore not retrieved; this was a column-naming issue, not respondent nonresponse. The original preparation procedure is retained to reproduce the profiles actually used in the study. WVS interview and locally generated row identifiers are not included in model prompts.

### `2_WVS_predict.ipynb`

Sends respondent profiles to one LLM at a time and saves respondent-level predictions. The notebook contains the exact prompt, model configuration, endpoint settings, batching logic, and technical audit information.

Required environment variables are:

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `GEMINI_API_KEY`
- `DEEPSEEK_API_KEY`
- `DASHSCOPE_API_KEY`
- `DEEPINFRA_API_KEY`

API keys are not stored in this repository.

### `3_WVS_Human_LLM_Analysis.ipynb`

Runs the main human-LLM analyses, including raw income gradients in mean life satisfaction and well-being dispersion, scale-normalised dispersion profiles, profile-comparison tests specified in the 23 September analysis plan, direct country-adjusted normalized-SD regressions (revised main Table 1), supporting RIF variance regressions (Table S6), RIF-Oaxaca decompositions (1,000 country-cluster bootstrap draws, seed 20260925), weighting robustness checks, distributional-tail analyses, and country-level gradient-fidelity analyses. The pooled primary tests retain all 66 countries. Exploratory main country-gradient plots exclude Iraq (65 countries); the corresponding full 66-country plots are supplementary.

### `4_WVS_Generalization_Other_Characteristics.ipynb`

Extends the scale-normalised heterogeneity analysis to employment status, educational attainment, marital status, and perceived freedom and control. Includes 2,000 paired country-cluster bootstrap replications for the four SD ratios across all seven sources (Table S9).

### `5_WVS_OLS_Lasso_NonLLM_Benchmark.ipynb`

Implements the post-preregistration supervised benchmark (Section 3.6) using five-fold out-of-fold OLS and Lasso predictions trained on observed WVS life satisfaction. The notebook compares overall dispersion compression and normalized income-dispersion structural fidelity with the human benchmark and the six LLMs. The integer-rounded OLS/Lasso sensitivity is included (Table S4). These models are diagnostic benchmarks rather than directly comparable zero-shot substitutes because they are trained on observed life-satisfaction outcomes from the study sample.

The appended **Additional exploratory paired slope contrasts (Table S10)** section reproduces the comparisons in Section 4.3. It uses 1,000 paired country-cluster bootstrap draws (seed 20260923), shared across all sources, with fixed full-sample human income-group shares and an equally weighted linear slope across the ten normalized income-group SDs. The reported 95% percentile intervals are pointwise, unadjusted for multiple comparisons, and conditional on the saved out-of-fold predictions; models are not refitted within bootstrap draws. The full output also includes LLM-minus-human contrasts for comparison.

### `6_WVS_Multimodel_Mechanism_Income_Ablation.ipynb`

Implements the follow-up income-cue mechanism analysis. It reconstructs the fixed stratified sample of 2,000 WVS respondents (200 per original income group), reuses the frozen Claude Sonnet 5 mechanism predictions, and analyzes two preregistered manipulations: a counterfactual income sweep in which each respondent is assigned all ten income positions while every other profile characteristic is held fixed, and an income-ablation condition in which Q288 is removed from the profile.

The notebook also analyses the post-preregistration no-income replications for Gemini 3.8 Flash and DeepSeek V4.1 Flash, applies the same full-sample human income-group weights used in the primary normalization, and conducts 1,000 paired country-cluster bootstrap replications. Existing Claude mechanism data are required; `ALLOW_NEW_CLAUDE_CALLS = False` prevents accidental recollection. Gemini and DeepSeek historical ablation files are required by default; `ALLOW_NEW_ABLATION_CALLS = False` prevents accidental new collection. Raw-SD bootstrap outputs for Table B7 and the Claude sweep mean gradient are saved separately.

### `7_SSCR_Additional_Robustness.ipynb`

Reproduces additional analyses and figures (legacy filename retained): pooled LLM individual-level accuracy (Table S7), pooled normalized income slopes with and without Iraq (Table S8), the flat-profile RMSD benchmark, and finalized plotting code for Figure 2 (human country-bootstrap confidence band) and Figure 4 (65-country panel comparison). It optionally calculates OLS/Lasso individual accuracy if Notebook 5's out-of-sample prediction file is present. This notebook makes **no LLM API calls** and does not alter the primary tests in the later analysis plan.

### `8_BDS_Prespecified_Robustness.ipynb`

Reproduces Appendix B Tables B3–B6 from Notebook 3's frozen analysis dataset: income-specific LLM/human SD ratios, normalized slopes for alternative inequality measures, MAE against the human income-group median and empirical quantiles. The original registration included SD ratios, CV, Gini, tails and income-specific MAE; variance/IQR are additional, and empirical quantiles replace planned unconditional quantile regressions. No API calls are made.

## Reproduction order

Run from the repository root in numerical order, using the original saved predictions for exact numerical reproduction. Notebook 2 is a data-collection notebook: skip API calls if the original prediction files are present. New calls are costly and need not reproduce the original outputs exactly. For a fresh local environment, install the dependencies imported in the notebooks (numpy, pandas, matplotlib, scipy, statsmodels, patsy, adjustText, scikit-learn, tqdm, and Jupyter; provider SDKs only for new collection).

1. `1_WVS_prepare.ipynb`
2. `2_WVS_predict.ipynb` separately for each model
3. `3_WVS_Human_LLM_Analysis.ipynb`
4. `4_WVS_Generalization_Other_Characteristics.ipynb`
5. `5_WVS_OLS_Lasso_NonLLM_Benchmark.ipynb` (includes the additional paired contrasts for Table S10)
6. `6_WVS_Multimodel_Mechanism_Income_Ablation.ipynb`
7. `7_SSCR_Additional_Robustness.ipynb`
8. `8_BDS_Prespecified_Robustness.ipynb` (requires Notebook 3's frozen dataset)

### Reproducing Table S10 without refitting models

Run only the new, self-contained Table S10 code cell at the end of Notebook 5, using the original saved files:

- `output/full_wvs/analysis_locked/00_frozen_analysis_dataset.csv` (Notebook 3)
- `output/full_wvs/non_llm_benchmarks_exact_inputs/02_OOF_predictions_OLS_Lasso.csv` (Notebook 5)

The cell checks respondent-ID alignment, country, income and observed life satisfaction, and the completeness and range of predictions. It saves `SMR_paired_slope_contrasts.csv` in `output/full_wvs/non_llm_benchmarks_exact_inputs/`. The 12 LLM-minus-OLS and LLM-minus-Lasso rows reproduce Table S10; the six LLM-minus-human rows provide a cross-check against the primary slope contrasts. No API calls or model refits are required when the original inputs are available. Adjust the input paths in the cell if necessary. The aggregate reference results (no respondent-level records) are included as [`SMR_paired_slope_contrasts.csv`](SMR_paired_slope_contrasts.csv) at the repository root.

### Other reproduction notes

Notebook 6 reuses original observed-income predictions from Notebook 2 and the frozen Claude mechanism outputs when those files are present. The original frozen Claude file `output/full_wvs/mechanism_claude/claude_mechanism_predictions_N2000.csv` and the Gemini and DeepSeek no-income files (`gemini_no_income_N2000.csv` and `deepseek_no_income_N2000.csv` in the same directory) must be available for exact replication. The original six model predictions must also be available under `output/full_wvs/predictions/`. Notebook 6 does not reconstruct the original historical Claude API calls. Notebook 7 reads the saved original respondent-level data and predictions and the outputs from Notebooks 3 and 5. It creates CSV outputs under `output/full_wvs/sscr_additional_robustness/` and figure files under the same directory.

## Main methodological distinction

The paper distinguishes between two aspects of distributional fidelity:

- **Scale fidelity:** whether a model reproduces the overall amount of human dispersion.
- **Structural fidelity:** whether it reproduces where relatively greater and lower dispersion occurs across social groups.

To study structural fidelity independently of overall compression, within-group standard deviations are normalised by each source's own weighted-average standard deviation, using fixed human group shares as weights. Section 2 of the manuscript sets out the level–shape distinction and the global profile equality test. The law of total variance motivates the supervised comparison: a true conditional-mean predictor lacks the within-profile variance component, but arbitrary point predictors and stochastic LLM outputs need not exhibit compression. The linear supervised benchmarks are empirical references for the same information set, not estimates of the unique dispersion structure implied by those characteristics.

With one generated prediction per respondent profile, the observed dispersion combines systematic differences across heterogeneous profiles with any stochastic variation in the individual generation; these components cannot be separated without repeated predictions for the same profiles. Provider-default generation settings were not harmonized.

## Reproducibility

The notebooks contain the data-processing, prompting, prediction, primary-analysis, exploratory-analysis, supervised-benchmark, mechanism-analysis, and supplementary-check code used for the paper, including the new Table S10 comparisons. Legacy notebook filenames are retained so existing reproduction paths continue to work. Stored execution outputs have been removed from the repository copies; code and markdown cells are retained.

WVS Wave 7 v6.0.0 microdata are obtainable from the World Values Survey Association and are not redistributed here. Respondent-level profiles, historical LLM predictions, out-of-fold benchmark predictions and API credentials are not included in the public repository. Exact numerical reproduction requires the original local input and saved prediction files; fresh API calls are not an exact substitute for historical predictions. Before acceptance, permanent archiving and access arrangements for code and shareable replication materials will be established, subject to WVS data-use conditions and other applicable restrictions. The permissibility of public deposit of historical predictions and derived analytical data has not yet been established; where public deposit is not permitted, access arrangements will be specified in consultation with the journal. Do not commit respondent-level data, profiles, prediction files, generated archives or credentials.

## Citation

A manuscript citation will be added when the paper is publicly available.
