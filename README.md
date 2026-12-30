Biofilter models: task-matched validation
Release package v1.3.0, based on the complete author-supplied
Kaggle run biofilter_run_20261201T114120Z_ba14d8.
The research archive is published at https://doi.org/10.5281/zenodo.24861023.

The associated manuscript is:
How reliable are machine-learning models of biofilters? Task-matched validation,
naive baselines and physics-based alternatives for VOC and H2S biofiltration.
Scope and principal findings
- Dataset A: 72 toluene observations from two biotrickling filters.
- Dataset B: 54 H2S observations from 18 triplicated conditions.
- Dataset C: exploratory siloxane analysis with 75 eligible L3 and 80 eligible D4
  records. These subsets overlap; they are not 155 independent experiments.
- Random, grouped and temporal holdouts evaluate different prediction tasks.
  Flexible learners' random-split advantage did not establish transfer to new phases,
  factor levels or reactors.
- A mechanistic plus GP-residual model improved condition-out prediction for B,
  but did not improve the difficult EBRT extrapolation over its mechanistic core.
- Persistence was competitive for A; smoothing gave a small numerical improvement.
- Grouped residual calibration improved empirical interval coverage, without
  guaranteeing nominal coverage or narrow intervals.
- For C, operational ridge had the lowest MAE at the day-108 cutoff. Rankings
  changed at other cutoffs: the training mean was best for both pollutants at day 124.
  Full cutoff results are included rather than inferred from truncated notebook displays.
Files
Path	Contents
biofilter_full_analysis.ipynb	Clean notebook: code sources identical to the provided executed notebook; outputs cleared
executed/biofilter_full_analysis_executed.ipynb	Original uploaded execution record, preserved byte for byte
results/core/	Core A/B CSV tables and generated figures
results/dataset_C/	Complete C predictions, fold metrics, split audit, selected parameters, summaries and figures
results/environment.json	Versions recorded by the completed run
results/input_manifest.json	SHA-256 hashes and sizes of all three actual run inputs
results/file_manifest.json	Original run file checksums; paths are relative to results/
data/toluene_cofeed_clean.csv	Unchanged A CSV from the previous public archive, matching the new run's input hash
data/README.md	Required external inputs and original source links
manuscript/	Manuscript, supplement and figures synchronised to the new supplied results
audit/	Arithmetic and integrity verification, comparison with v1.2.1 and manuscript diffs
requirements.txt	Environment recorded by this run
CITATION.cff, .zenodo.json	Software citation and archive metadata
Reproduce locally
Use Python 3.13.16 for the closest match to the recorded environment.
python -m pip install -r requirements.txt
jupyter notebook biofilter_full_analysis.ipynb
Place the three inputs in data/ before using Run All. Dataset A is included;
obtain the B and C Excel workbooks from their original repositories (see data/README.md).
Alternatively set BIOFILTER_DATA_DIR to a directory containing all three files.
The notebook checks inputs before starting expensive analyses and creates a new
timestamped run directory. The final cell checks outputs and exports a ZIP.
Core results and C results are kept in separate subdirectories.
For the current analysis, use results/core/ and results/dataset_C/.
Files directly under results/ include legacy outputs retained from earlier releases;
some differ from the current results and must not be mixed with them.
Reproduce on Kaggle
Import the clean notebook and attach the three data files as inputs. Use CPU and
Run All. The notebook discovers /kaggle/input files without hardcoded account or
dataset-slug paths. No internet download is required by the analysis itself.
The supplied complete run took approximately 31 minutes between output-directory
creation and final export; this is not a hardware-independent runtime guarantee.
Scientific settings
The model settings, search grids, bootstrap counts, simulation counts, target
definitions and cutoff values are retained from the provided executed code.
The complete run includes nested tuning and 30 simulated datasets per setting.
The bootstrap intervals are descriptive, without adjustment for multiple comparisons.
The calibration procedure uses cross-validated absolute residuals; it is not the
standard split-conformal construction or CV+.

The original C internal label random_day was renamed mixed_day during notebook
cleaning to describe deterministic GroupKFold by day. Numeric targets, fold membership
rules and metric definitions were retained. Failed inner searches are recorded;
the supplied run records zero such failures.
Verification and environment changes
The uploaded execution record has 23 sequentially executed code cells and no
recorded cell errors. All 52 original manifest entries pass SHA-256 and size checks.
For C, all 408 outer-model metric rows were recomputed from 8,544 saved prediction
rows and matched. Day-grouped OOF coverage and chronological cutoff boundaries
were also checked. Models were not refitted during packaging.

This run used Python 3.13.16, NumPy 2.1.3 and XGBoost 3.4.1; the older recorded
environment used Python 3.12.13, NumPy 2.0.2 and XGBoost 3.2.0.
Several numerical outputs differ slightly from the previous archive. Multiple
dependencies changed together, so the comparison does not identify a single cause.
The manuscript supplied here uses the new run consistently. Do not mix its figures
with the earlier manuscript's rounded tables.

A borderline bootstrap result changed: the monotone-XGBoost moisture-out difference
has a descriptive interval of [0.01, 6.90], previously [-0.01, 6.90]. The near-zero
endpoint should not be interpreted as strong or population-level evidence.
Figures and manuscript mapping
Source	Manuscript figure
manuscript/Fig1_study_workflow.pdf	Figure 1: manually prepared workflow
manuscript/Fig2_validation_designs.pdf	Figure 2: manually prepared split schematic
results/core/Fig2_A_mechanistic_trajectories.png	Figure 3
results/core/Fig3_random_vs_honest_both.png	Figure 4
results/core/Fig6_B_error_by_level.png	Figure 5
results/core/Fig4_A_forecasts.png	Figure 6
results/core/Fig5_A_adaptive_model.png	Figure 7
results/core/Fig7_conformal_coverage.png	Figure 8
results/core/Fig8_simulation_inflation.png	Figure 9
results/dataset_C/L3_random_vs_forward.png and D4_random_vs_forward.png	Figure 10
results/core/FigS1_forecast_sensitivity.png	Supplementary Figure S1
The notebook generates the numerical analysis figures. The two manually prepared
schematics are included separately rather than claimed to be regenerated by the code.
Supplementary Table S11/S11b reports all three temporal cutoffs for C.
Citation and release DOI
The reproducibility package (v1.3.0) is available on Zenodo.

Authors
1. Alireza Rezaee (Corresponding author)
2. Behrad Mashadi Zamani Jalayer
3. Ali Borazjani
4. Alireza Shamsi Saeedabad

Department of Mechatronics, School of Intelligent Systems,
College of Interdisciplinary Science and Technology,
University of Tehran, Iran.
- Current archived version: https://doi.org/10.5281/zenodo.24861023
- Concept DOI: https://doi.org/10.5281/zenodo.23182467
- Previous version (v1.2.1): https://doi.org/10.5281/zenodo.23614289
Please cite the specific software version used in your research
and acknowledge the original dataset sources.
Original data sources
- A: Xue et al. (2024), https://doi.org/10.1371/journal.pone.0302487
- B: Zarei et al. (2025), https://doi.org/10.6084/m9.figshare.30266404
- C: Gonzalez-Cortes et al., Mendeley Data v1,
  https://doi.org/10.17632/rw8bpx9drv.1 ; associated paper
  https://doi.org/10.1016/j.wasman.2024.06.002
MIT applies to the code. Original research data retain their source terms and
attribution requirements. Third-party B/C workbooks are referenced, not bundled.
Repository integrity
SHA256SUMS.json records the SHA-256 digest of every file in the current
repository snapshot except itself. The archived Zenodo release remains a separate
published file snapshot; the GitHub metadata and manuscript corrections postdate
that archived ZIP.
