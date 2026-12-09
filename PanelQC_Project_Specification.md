# PanelQC — gnomAD Coverage Explorer

Advanced Programming — Bachelor’s Degree in Genomics
Teacher: Andrea Giovanni Nuzzolese
Project specification and assessment rubric

## 1. Goal and scientific context

Design a modular local web application for exploring how well genes and teaching panels are covered in the gnomAD reference cohort. Identify poorly covered coding regions, compare quality criteria and show how conclusions change when thresholds change. You choose the architecture and class responsibilities.

The supplied data are real gnomAD v4.0 exome coverage summaries on GRCh38, extracted from the UCSC bigWig distribution. Each position has cohort mean/median depth and the fraction of samples reaching specified depths. These are aggregate statistics, not individual sample measurements. They cannot identify failing individuals or establish the fraction of individuals with an entire gene adequately covered. There are no sample IDs or laboratory batch comparisons in this project.

[Source: UCSC gnomAD v4.0 Exome Coverage — definitions and methods](https://genome.ucsc.edu/cgi-bin/hgTrackUi?db=hg38&g=gnomad4ExomeCoverage)

The source summaries are derived from gVCF coverage blocks, not newly computed base-by-base read counts. Interpret them as published coverage summaries. The teaching panels and configurable thresholds are educational choices, not validated clinical tests.

## 2. Supplied input

The main dataset contains 421,311 target-position records from 2,213 coding segments of 78 genes. Three overlapping thematic panels are supplied. For each gene, the preparation selects one RefSeq NM_ transcript with the longest coding sequence; transcript ID resolves ties. This is a reproducible teaching choice, not a MANE/canonical-transcript claim.

| File | Meaning |
|---|---|
| coverage.tsv.gz | One row per target position; target_id, gene, chrom, position, mean_depth, median_depth, and fraction_ge_10x/20x/30x/50x/100x. Fractions use the range 0–1. |
| targets.csv | One row per coding segment: target_id, gene, transcript_id, chrom, start, end, strand, length_bp. |
| panels.json | Nested panel groups with gene lists at leaves. Genes can belong to more than one group. |
| DATA_GUIDE.md and provenance.json | Field definitions, coordinate conventions, sources, extraction choices and checksums. |
| fixtures/ | Small explicitly synthetic inputs for checking calculations and missing-value handling. Keep separate from real data. |

Read the supplied files locally with Pandas and the standard library. The main coverage table already includes gene and target labels: no interval intersection or advanced join is required. Internet access, BigWig processing, BAM/CRAM processing and source-data extraction are not student tasks.


---

## 3. Data integrity and interpretation

Target start/end use zero-based, half-open coordinates [start, end); coverage position is one-based, so start < position ≤ end. length_bp = end − start. Target IDs are unique. Validate that each target has exactly its expected positions without duplicates, that labels agree, and that panel gene references exist. An absent expected row is malformed input; a present row with an empty metric is missing information.

Observed depths must be finite and non-negative; fractions must lie in [0,1] and be non-increasing as the depth threshold increases. Use a numerical tolerance of 10⁻⁶ for consistency checks on fractions; do not silently repair data. Missing metrics remain missing. Zero is observed zero, not missing data. Input validation must preserve the previous valid dataset when a replacement is rejected.

When selecting several groups, resolve their nested gene lists recursively and remove duplicates. Count each selected genomic position once in panel totals. The supplied coding segments do not overlap across genes; verify this property for replacement data or reject overlaps. Never take the simple mean of per-exon or per-gene percentages as the panel percentage: regions have different lengths.

## 4. Required quality rules

Define an abstract rule contract and implement both rules below. A position is evaluable only if the metric required by the selected rule is available. The analysis pipeline must invoke rules through the common contract.

| Rule | A position passes when… |
|---|---|
| Mean-depth rule | Its cohort mean_depth ≥ d. d is finite and positive; default 20. |
| Cohort-fraction rule | fraction_ge_dx ≥ q − 10⁻⁶ (floating-point tolerance). Select d from 10, 20, 30, 50, 100; 0 < q ≤ 1, default q=0.95 and d=20. |

For each target, gene and panel, report N = expected positions, A = evaluable positions and K = passing positions. Availability is A/N; adequate-position fraction is K/N. Unavailable positions remain in N and never count as passing. For non-empty selections, status is INCOMPLETE if A < N; otherwise PASS if K/N ≥ r; otherwise REVIEW. Use 0 < r ≤ 1, default 0.95. Equality counts as passing. Apply the 10⁻⁶ tolerance only to source fractions versus q, not to K/N versus r. Round for display only.

The two fractions have different meanings: q concerns samples at one position; r concerns positions in a region. Example: 8 passing positions out of 10 give K/N=0.8. With all positions evaluable and r=0.95, status is REVIEW; with one required metric missing, status is INCOMPLETE. The values of q and r must both appear in results when relevant.

Also report mean, minimum, maximum and population standard deviation (ddof=0) of available mean_depth values. These describe variation of the published position means across the selected region, not variability across individuals. If no values are available, display N/A and export an empty field. Empty selections yield an informative empty result, not a division by zero.


---

## 5. Numerical and tabular analysis

- Pandas: load the compressed TSV and metadata; inspect types and missing values; select by labels; filter and sort results; group by target and gene; build panel summaries; export the currently displayed results. Preserve identifier alignment after every selection.
- NumPy: construct an explicitly ordered positions × depth-thresholds matrix from the five fraction columns. Compare all columns with q using broadcasting, apply missing-value masks, and reduce along the position axis to obtain adequate-position fractions for every threshold. Also compute the depth summaries with NumPy. Document axes, shape and dtype.
- Sensitivity analysis: for one selected gene or panel, show how its adequate-position fraction changes across the five available depth thresholds at a fixed q. Repeat for at least three q values supplied by the user. Use vectorised comparisons; do not reconstruct individual sample data.
- Visualisation: provide a labelled Matplotlib sensitivity plot, and a depth profile for a selected coding segment. Use genomic positions on the latter x-axis, identify missing values, and label cohort mean depth correctly.
- Performance comparison: implement one calculation both with ordinary Python iteration and with NumPy; check equivalent results on the real dataset before comparing runtimes. Report dataset size, operation, machine/environment and repeated timings. Exclude file I/O and network time; do not assume NumPy must win every measurement.
## 6. Software design and advanced Python

Encapsulate the dataset and its metadata. Use a clear public API, a validated writable property and a read-only property. Invalid updates leave the previous valid state intact. Explain copies versus views; callers must not corrupt internal tables or arrays by modifying returned objects.

Use ABC with an abstract evaluation method and an abstract descriptive property for the quality-rule contract. Implement the two concrete rules, with shared behaviour reused through inheritance. Invoke them polymorphically; adding a rule should not require duplicating the analysis pipeline. Explain the common return contract, including evaluability.

Use functions as values in a registry or another explicit dispatch structure; a higher-order function accepting a callable; and a function factory returning a closure with a captured configuration value. Each must serve an actual application operation. A decorator alone is not sufficient evidence for all three requirements.

Write a parameterised validation decorator and a second useful decorator, for example timing. Stack them on a real operation; preserve metadata with functools.wraps and forward *args/**kwargs. Explain decorator order. Use variable positional arguments for multiple analyses/rules, keyword options, **kwargs for report metadata, and meaningful iterable/dictionary unpacking.

Resolve the nested panel groups recursively with an explicit base case. Keep loading, domain objects, analysis and web presentation separable; analytical functions must run without Flask. No UML diagrams or CRC cards are required.


---

## 7. Local web application

Run Flask locally and use a normal browser. Document exact setup/startup commands and the local URL. No public deployment, pyngrok or Flask test client is required. Use Jinja templates with a shared base, loops, conditions and escaped user input. Use GET for exploration, POST for uploads/preferences, url_for and redirects after successful POST requests.

- Start with the supplied dataset. Allow replacement upload of coverage.tsv.gz or its decompressed TSV, using the same fixed target metadata. Show useful validation errors and retain the prior valid data on failure. The system serves one local operator; multi-user isolation and permanent storage are not required.
- Provide a form selecting panel/group, optional gene, rule and parameters. Show target/gene summaries with counts, fractions, statuses and active settings. Support status filtering and sorting by adequate-position fraction or identifier. Provide a meaningful empty-result message.
- Use a gene identifier in a detail-route URL. Show its coding-segment results and allow selection of a segment for the depth profile. Show the sensitivity analysis for a selected gene or panel. Unknown identifiers return a meaningful 404.
- Provide panel comparisons and a CSV download matching the displayed filtered rows, ordering, active rule and parameters. Panel totals are computed from selected positions before a result-status filter; clearly label this scope.
- Remember only small preferences in the Flask session and provide a reset action. Do not store datasets or matrices in cookies. A preference session is not authentication.
## 8. Verification and deliverables

Submit a GitHub repository with source code, templates, dependencies, README, attribution/provenance, AI-use declaration, analytical checks, a manual browser checklist and a project report in PDF. Include the small fixtures. Make the real dataset available as an attached release/download with checksum, or include it if repository size permits. The app must run offline after setup and data acquisition.

Use assertions for the analytical core; no testing framework is required. Verify the public fixture results, equality at thresholds, the precedence of INCOMPLETE, all-missing metrics, unequal target lengths, duplicate panel membership, column/row reordering, malformed data, empty selection and encapsulation. Verify that counts add up and K ≤ A ≤ N. Compare CSV exports with browser results and record expected/observed browser outcomes.

Write a concise report (suggested 4–6 pages) explaining the architecture in prose/tables, data modelling, OOP principles, roles of NumPy/Pandas, recursion and decorators, formulas and denominator choices, performance results, limitations and verification. Include a feature-to-code map. Be ready to explain your code and make a small change during discussion.

The teacher will communicate the academic year, deadline, individual/group policy, repository visibility and project weight in the final exam. These administrative decisions are not specified here.


---

## 9. Use of AI tools

It is forbidden to use AI tools to carry out the entire project autonomously, without meaningful human interaction, supervision and intellectual contribution. Submitting a project produced end-to-end by an AI agent after a single instruction, without actively designing, reviewing, understanding and verifying the work, is not permitted. Merely launching a tool, accepting its output or changing a few names does not constitute meaningful participation.

AI tools may support specific tasks, such as discussing an approach, clarifying a concept, reviewing a limited code fragment or investigating an error. You remain responsible for every submitted component, including AI-assisted code, documentation and tests. You must be able to explain, verify and modify it.

An AI-use declaration is mandatory, including when no AI was used. Record tools and models (where known), tasks, affected files/sections, representative prompts or a concise account of the interaction, accepted/modified/rejected suggestions, and checks performed. Identify substantial generated code or passages. Avoid including credentials or personal data in excerpts.

If no tools were used, state: “I declare that I did not use AI tools in preparing this project.” Declared, permitted assistance does not automatically reduce the mark. Assessment concerns correctness, design, demonstrated understanding and transparency. Automated AI-detection scores alone cannot establish compliance.

## 10. Public calculation fixture

The synthetic fixture has two non-overlapping targets in one gene: T1 has two positions and T2 has eight. Their fraction_ge_20x values are T1=[1, 0.94] and T2=[0.99, 0.98, 0.97, 0.96, 0.95, 0.95, 0.95, 0.10]. With q=0.95, r=0.95:

| Region | N | A | K | K/N | Status |
|---|---|---|---|---|---|
| T1 | 2 | 2 | 1 | 0.50 | REVIEW |
| T2 | 8 | 8 | 7 | 0.875 | REVIEW |
| Gene/panel | 10 | 10 | 8 | 0.80 | REVIEW |

The gene score is 8/10, not the unweighted mean of 0.50 and 0.875. Selecting two panel branches that both contain this gene still gives N=10. In the missing-value variant, one passing T2 value is blank: the gene has A=9, K=7, K/N=0.70 and status INCOMPLETE. These synthetic fixtures do not modify or impute any real gnomAD values.

## Sources and reproducibility

Keep DATA_GUIDE.md and provenance.json with the dataset. The manifest identifies the extraction sources, transcript selection, coordinate conversion and file checksums. gnomAD-derived data are attributed and distributed under ODbL 1.0; see the data guide for source and licence links. Additional instructor preparation code is not part of the student implementation.

[gnomAD downloads](https://gnomad.broadinstitute.org/downloads)

[UCSC NCBI RefSeq annotation source](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/ncbiRefSeq.txt.gz)

