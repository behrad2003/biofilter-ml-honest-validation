# Analysis inputs

The included `toluene_cofeed_clean.csv` is byte-identical to the Dataset A input
recorded in this run and to the copy in the public v1.2.1 archive. Its experimental
source is Xue et al. (2024), DOI 10.1371/journal.pone.0302487, supporting raw data.

Also place these original files in this directory:

1. Dataset B: `DataSet.xlsx`, DOI 10.6084/m9.figshare.30266404.
2. Dataset C: `Data for Effect of toluene on siloxane biodegradation and microbial communities.xlsx`,
   worksheet `Fig. 2`, Mendeley Data v1, DOI 10.17632/rw8bpx9drv.1.

The exact input hashes and byte sizes used for the supplied execution are recorded
in `input_manifest.json`. These are input identifiers, not replacement datasets.
The C `results/dataset_C/cleaned_audit.csv` is a derived audit table and is not
silently substituted for the original source workbook.
