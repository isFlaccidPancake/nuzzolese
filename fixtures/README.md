# Public synthetic fixtures

These are deliberately synthetic teaching data, separate from the real gnomAD subset.
Load the fixture targets.csv and panels.json with these tables when checking the analytical core. They do not match the main dataset metadata and should be rejected as browser replacement uploads when main targets are active.

For CohortFractionRule at d=20, q=0.95, r=0.95:

| Input / region | N | A | K | K/N | Status |
|---|---:|---:|---:|---:|---|
| complete / T1 | 2 | 2 | 1 | 0.5 | REVIEW |
| complete / T2 | 8 | 8 | 7 | 0.875 | REVIEW |
| complete / DEMO or All | 10 | 10 | 8 | 0.8 | REVIEW |
| missing / T2 | 8 | 7 | 6 | 0.75 | INCOMPLETE |
| missing / DEMO or All | 10 | 9 | 7 | 0.7 | INCOMPLETE |

The two branches share DEMO: selecting All still gives N=10. The missing value is at chr1:201. Missing never means zero and stays in the denominator. The mean-depth rule at d=20 gives K=A=N for both files (the only absent metric is fraction_ge_20x), so all non-empty regions PASS. Fractions use tolerance 1e-6 when compared with q; the status threshold r uses the unrounded K/N directly.
