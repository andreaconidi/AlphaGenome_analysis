# AlphaGenome_analysis

# AlphaGenome variant effect scoring: *PRKN* in brain and substantia nigra

A Google Colab notebook that uses the [AlphaGenome] ((https://github.com/google-deepmind/alphagenome) API to predict the regulatory effect of a set of genetic variants in brain-related and substantia nigra conditions. Built for *PRKN* variants, but the gene, tissues and variant list are configurable.

**Each variant is scored independently.**  AlphaGenome compares the model's prediction for the reference sequence with the prediction for the alternate sequence of a single variant, in a 1 Mb window centred on it. Variants in the input file are never combined into haplotypes.


## What the notebook does
1. Connects to AlphaGenome with your API key.
2. Selects conditions: all biosamples whose name contains `brain`, plus `substantia nigra`.
3. Loads GENCODE v46 (hg38) and keeps MANE Select transcripts for gene annotation and plotting.
4. Reads your variant table, removes duplicates, normalises chromosome names and skips non-SNV/indel-style alleles (`-`, empty, non-ACGT).
5. Scores every variant in every selected condition using the recommended variant scorers, with a checkpoint per condition so an interrupted run can resume.
6. Writes tidy result tables and a variant x tissue summary of the predicted *PRKN* expression effect.
7. Plots REF vs ALT RNA-seq tracks for each variant.
   
## Requirements

- A Google account (Colab) or any Python 3 environment
- An AlphaGenome API key (see the [AlphaGenome documentation](https://github.com/google-deepmind/alphagenome) for access and terms; non-commercial use only)
- Python packages: `alphagenome`, `pandas`, `numpy`, `matplotlib`, `pyarrow` (all but `alphagenome` are preinstalled in Colab)

## Input format

A tab-separated file with a header and these columns. Coordinates are **hg38**, **1-based**:

```
chrom	pos	ref	alt
chr6	161575883	A	T
chr6	162706270	C	T
chr6	161546265	T	C
```

If your variants are hg19, lift them over to hg38 first. The `chr` prefix is optional.

## Usage

1. Open `alphagenome_prkn_variant_scoring.ipynb` in Google Colab.
2. Upload your variant file to `/content/` (or change `VARIANTS_FILE`).
3. Edit the **User parameters** block in the setup cell:

   | Parameter | Meaning |
   |---|---|
   | `VARIANTS_FILE` | Path to the tab-separated variant file |
   | `GENE_OF_INTEREST` | Gene symbol used to filter gene-level scores (default `PRKN`) |
   | `TISSUE_KEYWORDS` | Case-insensitive substrings matched against `biosample_name` (default `brain`) |
   | `EXACT_BIOSAMPLES` | Biosample names matched exactly (default `substantia nigra`) |
   | `PLOT_BIOSAMPLE` | Condition used for the REF/ALT track plots |

4. Run all cells. When prompted, enter your AlphaGenome API key.

### Runtime and cost

The notebook makes one API scoring call per variant per condition. For 14 variants and 73 conditions that is 1,022 calls,
which took about 5-6 minutes in testing. The run scales linearly with both numbers, so narrow `TISSUE_KEYWORDS` if you
only need a subset. Results are checkpointed in `results/checkpoints/`, so re-running the scoring cell skips conditions that are already done.

## Outputs

All files are written to `results/`:

| File | Content |
|---|---|
| `scores_all.tsv.gz` | Full tidy table: one row per variant x condition x track x scorer (gene and non-gene scorers) |
| `scores_<GENE>.tsv` | Rows restricted to the gene of interest |
| `<GENE>_RNA_SEQ_summary.tsv` | Pivot of `raw_score` for RNA-seq: variants (rows) x biosamples (columns) |
| `<variant>_RNA_SEQ.png` | REF vs ALT RNA-seq tracks around each variant |
| `checkpoints/*.parquet` | Per-condition intermediate results |

Download `results/` from the Colab file browser before the session ends, or mount Google Drive and point `OUT_DIR` there.

### Interpreting the scores

- `raw_score` is the model's predicted ALT vs REF difference for the given scorer. Its sign gives the direction
  (negative means the variant is predicted to reduce, e.g., expression) and its magnitude the effect size. Scales differ between scorers, so compare within a scorer, not across scorers.
- Gene-level scorers (RNA-seq, splicing) populate `gene_name`. Scorers on chromatin tracks (ATAC, DNase, ChIP) have no gene and appear with `gene_name = None`.
- Splicing scorers are particularly relevant for *PRKN* variants near exon boundaries.
- These are model predictions, not experimental measurements. Treat them as hypotheses for prioritisation and validate functionally.

## Notes and limitations

- `SC_GENE_EXPRESSION_DENOISED` scorers are excluded because they need a multi-dimensional cell-conditioning vector rather than a discrete condition.
- Indels given with `-` alleles are skipped; convert them to left-aligned VCF-style alleles to include them.
- The tissue selection by keyword also matches non-tissue biosamples with "brain" in the name (for example, specific cell types); inspect `combined_df` and adjust the parameters if you want a stricter set.
- The API and model versions evolve. This notebook uses `alphagenome.models.v2`; if imports fail, check the AlphaGenome release notes for renamed modules.

## Citation

If you use this notebook, please cite AlphaGenome:

> Avsec, Ž., et al. *AlphaGenome: advancing regulatory variant effect prediction with a unified DNA sequence model.* (2025)

Please check the [AlphaGenome repository](https://github.com/google-deepmind/alphagenome) for the current reference and license terms.

## License

Add your preferred license (for example MIT) for the notebook code. The AlphaGenome model and API are governed by their own terms.
