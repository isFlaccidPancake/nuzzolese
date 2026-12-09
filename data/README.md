# PanelQC real-data guide

## Dataset and purpose

The main table contains **421,311 coding positions**, **2,213 coding segments** and **78 human genes** on GRCh38. It is an educational subset of **gnomAD v4.0 exome aggregate coverage**, distributed as bigWig tracks by UCSC. It is not a collection of individual samples, variants or raw sequencing reads. No values were simulated or imputed in the main table.

The three thematic panels cover DNA repair/cancer, cardiac/muscle genes, and neurodevelopment/ion channels. They were selected for teaching, not as clinical recommendations. TSC1 and TSC2 intentionally appear in two panels. Panel membership does not establish a clinical association or diagnostic indication.

## Files and schema

- `coverage.tsv.gz`: gzip-compressed, tab-separated table with a header. Pandas can read it directly with `read_csv(..., sep="\t")`; compression is inferred from the filename. A browser file stream may require specifying compression explicitly.
- `targets.csv`: comma-separated metadata with a header.
- `panels.json`: dictionaries of named groups; leaves are lists of gene symbols. Resolve leaves recursively and deduplicate symbols. Do not treat dictionary keys as gene symbols.
- `provenance.json`: sources, extraction decisions, checksums and observed missing-value counts.

| Coverage column | Meaning |
|---|---|
| target_id | Coding-segment identifier matching targets.csv |
| gene | RefSeq gene symbol matching the target metadata |
| chrom | GRCh38 chromosome name, including the chr prefix |
| position | One-based genomic position |
| mean_depth | Published mean coverage depth across cohort samples at this position |
| median_depth | Published median coverage depth across cohort samples at this position |
| fraction_ge_10x | Fraction of cohort samples reaching at least 10× at this position |
| fraction_ge_20x | Corresponding fraction for 20× |
| fraction_ge_30x | Corresponding fraction for 30× |
| fraction_ge_50x | Corresponding fraction for 50× |
| fraction_ge_100x | Corresponding fraction for 100× |

Fractions are in **[0,1]**, not 0–100. The units of depth are ×; fractions are dimensionless. Empty metric cells mean unavailable source values, never zero. All expected coding-position rows are present, including positions where a metric is unavailable. An absent row is therefore malformed input.

The target table has `target_id, gene, transcript_id, chrom, start, end, strand, length_bp`. Start/end are zero-based, half-open: length_bp=end−start. A coverage position belongs to the target when start < position ≤ end. For example, [100,102) produces position values 101 and 102. Strand does not change this coordinate rule.

Targets are labelled `GENE_CDS001`, etc., in **ascending genomic order**, including for negative-strand genes. The suffix is not a biological transcript exon number. Only the coding portion of each exon is included; UTRs are excluded. Target rows do not overlap, including across selected genes.

## Transcript selection

For each selected symbol, the preparation considered RefSeq `NM_` transcripts on primary chromosomes chr1–chr22, chrX and chrY. Exons were intersected with the annotated CDS interval. The transcript with the longest resulting total coding length was selected, breaking ties by ascending transcript accession. This is a fixed, reproducible teaching choice; it is **not** a MANE, canonical or clinically preferred transcript designation. IDs and exact coordinates are shipped with the data.

## Scientific interpretation

The source coverage summaries are derived from gVCF blocks using block-level median depth. Consequently, adjacent coding positions can have equal values; these should not be interpreted as independently recomputed raw read depths.

There is no sample-by-gene matrix here. The five-column NumPy matrix has **positions as rows and depth thresholds as columns**. A value of 0.95 in fraction_ge_20x means 95% of cohort samples reach 20× at that position. It does not identify those samples and cannot establish how many samples satisfy a criterion across an entire gene. The cohort composition and source processing influence these summaries; no batch comparison or individual diagnosis is possible from this subset.

The project reports what fraction of selected coding positions satisfy a configurable criterion. Regions differ in length, so combine counts and divide by total positions. Do not average target percentages without length weighting. Deduplicate genes when selecting overlapping panel branches.

## Numerical conventions

BigWig values use floating-point representation. The TSV preserves extracted values with 17 significant digits, including small binary representation errors. Do not round the input before analysis.

- For comparing source fractions with q, use `fraction >= q - 1e-6`, combined with an availability mask. The same convention applies to sensitivity analysis and ordinary-Python comparison code.
- Use tolerance 1e-6 when validating fraction monotonicity across thresholds, comparing any two observed values even if intermediate columns are missing. Fractions must still be in [0,1].
- Use `mean_depth >= d` for the mean-depth rule.
- Use unrounded `K/N >= r` for the regional status threshold, without the source-fraction tolerance.
- Missing values are masked, excluded from A and K, and retained in N. Status INCOMPLETE takes precedence over PASS/REVIEW.
- Compute population standard deviation (`ddof=0`) over available position mean_depth values; this is spatial variability of cohort position means, not inter-individual variability.

The supplied main dataset is immutable reference input. A replacement coverage file in the application must use the same target metadata and exact position set. Its order may differ. The synthetic fixtures have their own metadata and are for separate analytical-core checks.

## Provenance, attribution and licence

Prepared on 8 December 2026. **Version 4.0** is explicitly pinned; it is not a claim that this is the latest gnomAD release. The coverage track directory is:

https://hgdownload.soe.ucsc.edu/gbdb/hg38/gnomAD/coverage/v4-exome/

Definitions and methods:

https://genome.ucsc.edu/cgi-bin/hgTrackUi?db=hg38&g=gnomad4ExomeCoverage

gnomAD downloads:

https://gnomad.broadinstitute.org/downloads

RefSeq annotation snapshot was downloaded from:

https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/ncbiRefSeq.txt.gz

The upstream RefSeq URL can change; provenance.json records the downloaded annotation checksum. The selected transcript records and coordinates are preserved in the instructor preparation materials. The source schema accompanies them. The bigWig URLs identify the version; the manifest does not claim whole-file checksums for those remotely accessed files. The distributed TSV checksum identifies this exact teaching snapshot.

**Attribution:** gnomAD Consortium; coverage distribution hosted by UCSC Genome Browser; gene coordinates from NCBI RefSeq via UCSC. gnomAD-derived data in this package are distributed under **Open Database License (ODbL) 1.0**:

https://opendatacommons.org/licenses/odbl/1-0/

Keep this attribution, licence notice, guide and provenance with redistributed data. The data licence notice does not specify the licence of students' original application code.

Students use the prepared local tables. Source extraction, pybigtools, HTTP range requests, genomic interval processing and downloads of multi-gigabyte source files are **not** required student work.
