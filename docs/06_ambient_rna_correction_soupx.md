# Stage 06 — Ambient RNA Correction (SoupX)

## Purpose

Estimate and remove ambient RNA contamination from each independently processed 10x library while preserving the original count matrix.

The objective is to reduce contamination originating from lysed cells and extracellular RNA prior to downstream expression-based analyses.

## Scope

This stage performs ambient RNA estimation and correction only.

It does not:

* remove cells
* remove genes from the final expression matrix
* perform canonical downstream normalization
* identify highly variable genes for downstream analysis
* perform canonical dimensionality reduction
* perform biological clustering
* detect doublets
* annotate cell types

Temporary normalization, feature selection, PCA, and clustering are generated solely to support contamination estimation.

Temporary clustering assignments and relevant parameters should be recorded for provenance but are not treated as canonical downstream analysis results.

## Inputs

Per-library or combined QC-annotated SingleCellExperiment objects from Stage 05.

Corresponding per-library Cell Ranger outputs:

* raw feature-barcode matrix
* filtered feature-barcode matrix

Required:

* counts assay
* unique feature identifiers
* gene symbols
* cell barcodes
* library identifiers
* Stage-05 QC annotations

Ambient contamination estimation and correction should be performed independently for each library or droplet capture.

If the required raw droplet matrices are unavailable, document the limitation and proceed without SoupX rather than applying an unsupported correction.

## Input validation

Before contamination estimation, verify that:

* Stage-05 object is a valid SingleCellExperiment
* counts assay exists
* count matrix contains finite, nonnegative integer values
* feature identifiers are unique
* cell identifiers are unique within the relevant library
* Cell Ranger raw and filtered matrices are present and readable
* raw and filtered matrices have consistent feature identifiers
* filtered barcodes are present in the corresponding raw matrix
* Stage-05 cell barcodes match the corresponding Cell Ranger filtered barcodes
* Stage-05 counts exactly match the filtered Cell Ranger matrix after alignment by feature identifiers and barcodes

The pipeline should terminate if any material inconsistency is detected.

## Feature selection

Only Gene Expression features should be used.

Other feature types (e.g. antibody capture, CRISPR guides, multiplexing tags) should be excluded prior to contamination estimation.

Feature-type selection should be configurable.

Unique feature identifiers should be preserved throughout processing. If gene symbols are used internally by SoupX, maintain an unambiguous mapping back to the original feature identifiers.

## Temporary preprocessing

Temporary preprocessing is performed only to generate coarse transcriptional clusters required by SoupX.

Recommended workflow:

* library-size normalization
* log transformation
* gene variance modelling
* highly variable gene selection
* PCA
* shared nearest-neighbor graph construction
* graph-based community detection (e.g. Louvain, Leiden, or Walktrap)

Relevant parameters and random seeds should be recorded.

Temporary clustering assignments must be aligned to the corresponding filtered matrix barcodes.

These intermediates are not retained as canonical downstream analysis results.

## Temporary feature filtering

To improve clustering stability, genes expressed in very few cells may be excluded from the temporary clustering workflow.

This filtering applies only to temporary preprocessing and must not alter:

* Stage-05 counts
* SoupX input matrices
* final corrected count matrices

The minimum detection threshold should be configurable when temporary feature filtering is used.

## Contamination estimation

The default implementation uses SoupX.

Recommended workflow:

* construct SoupChannel using the raw and filtered matrices
* estimate the ambient RNA profile
* provide temporary cluster assignments
* estimate the library-level contamination fraction using automatic estimation
* correct counts using integer rounding

The estimated contamination fraction (`rho`) should be recorded for each library.

Record the SoupX version, estimation parameters, permitted contamination range, and relevant warnings or estimation failures.

Inspect estimates that fall at the boundaries of the permitted contamination range. A targeted sensitivity analysis may be performed when boundary-constrained estimates or other diagnostics raise concerns.

Do not silently substitute an arbitrary contamination fraction when automatic estimation fails. Investigate the failure and document any alternative estimation strategy.

## Validation

Following correction, verify that:

* corrected matrix dimensions are unchanged
* feature identifiers and order are unchanged
* cell identifiers and order are unchanged
* corrected counts contain only finite, nonnegative values
* corrected counts are integer-valued when integer rounding is requested
* corrected counts do not exceed corresponding original counts
* sparse matrix representation is preserved
* original counts remain unchanged
* original cell and feature metadata are preserved

Identify cells with zero total UMIs following correction and document their handling before downstream normalization.

No cells should be silently removed during this stage.

## Summary statistics

At minimum, calculate and report per library:

* estimated contamination fraction (`rho`)
* total UMIs before correction
* total UMIs after correction
* total UMIs removed
* observed fraction of UMIs removed
* number of cells and features
* temporary clustering summary

At the individual-cell level, calculate:

* original UMIs
* corrected UMIs
* removed UMIs
* observed fraction of UMIs removed

Export the estimated ambient RNA profile for each library and summarize the most abundant ambient genes.

Generate gene-level correction summaries containing:

* feature identifier
* gene symbol
* original counts
* removed counts
* observed fraction of counts removed

Distinguish estimated contamination fractions from observed fractions of counts removed. Similarly, distinguish ambient-profile gene abundance from the magnitude of gene-level correction.

Recommended diagnostic figures include:

* estimated contamination fraction by library
* top ambient-profile genes by library
* distribution of per-cell removed fractions
* original versus corrected UMI counts
* correction magnitude versus original library size
* correction magnitude versus relevant original QC metrics

## Outputs

Processed objects:

```text
data/processed/06_ambient_rna_soupx/
    *_soupx_annotated_sce.rds
    combined_stage06_soupx_annotated_sce.rds
```

Diagnostic results:

```text
results/06_ambient_rna_soupx/
    tables/
        input_validation_summary.tsv
        soupx_library_summary.tsv
        soupx_per_cell_correction_summary.tsv
        soupx_gene_correction_summary.tsv
        soupx_ambient_profiles_all_libraries.tsv
    plots/
    sessionInfo.txt
```

Additional per-library tables and estimation diagnostics may be retained when useful.

Alternative correction configurations should write to separate output directories without overwriting the primary analysis.

## Metadata stored

The corrected object should retain both the original counts and corrected counts.

Recommended metadata include:

```text
metadata(sce)$soupx
    method
    version
    date
    estimation_parameters
    estimated_contamination_fraction
    total_original_umis
    total_corrected_umis
    total_removed_umis
    removed_fraction
    temporary_clustering
    estimation_warnings
```

For combined objects, retain library-specific contamination estimates and correction summaries in object metadata or corresponding output tables.

Corrected counts should be stored as a separate assay (e.g. `soupx_counts`) without modifying the original `counts` assay during Stage 06.

Original Stage-05 QC annotations should remain unchanged.

## Downstream integration

When ambient RNA correction is adopted, downstream expression-based analyses should consistently use the corrected count matrix.

A recommended convention is to assign corrected counts to the active `counts` assay at the beginning of downstream processing while preserving original counts in a separate `original_counts` assay.

Record the active assay and count provenance explicitly.

Original technical QC metrics should remain available. When corrected QC metrics are calculated, use the same feature definitions as the original QC analysis and distinguish corrected metrics from original metrics.

The filtering policy should explicitly state which metrics and thresholds are used.

For projects with existing uncorrected downstream analyses, preserve the original outputs and assess consequential changes introduced by ambient correction before replacing canonical results.

Depending on the project, relevant comparisons may include:

* doublet classifications
* cell retention
* normalization and feature selection
* clustering and population structure
* marker specificity
* biological annotations
* preservation of relevant biological expression programs

Fixed-cell or fixed-cluster comparisons may be used as targeted diagnostics. All comparisons involving subsetted objects or metadata must align cells and features by identifiers rather than relying on positional indexing.

The extent of downstream comparison should be proportional to the magnitude of correction, observed analytical changes, and biological objectives. Exhaustive parameter benchmarking is not required for routine analyses.

## Acceptance criteria

Before proceeding, verify:

* Stage-05 and Cell Ranger filtered matrices match exactly after alignment
* temporary clustering completed successfully
* contamination estimate generated for each library
* estimation parameters and relevant warnings recorded
* corrected count matrix validated
* original counts preserved
* corrected counts stored separately
* original QC annotations preserved
* sparse representation preserved
* library-level summary statistics generated
* ambient RNA profiles and gene-level correction summaries generated
* per-cell correction summaries generated
* relevant diagnostic figures generated
* metadata and software versions recorded
* any material limitations or deviations documented