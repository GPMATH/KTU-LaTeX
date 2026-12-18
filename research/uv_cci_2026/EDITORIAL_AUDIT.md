# Editorial audit: scientific-writing revision

Branch `revision/scientific-writing-cleanup`, created from `research/uv-cci-comprehensive-study-2026` at `619701c`. The original branch is unchanged.

## 1. Size

| Measure | Original (`619701c`) | Revised |
|---|---|---|
| Pages (`main.pdf`) | 30 | 28 |
| Words, full PDF text (`pdftotext`) | 9299 | 9162 (−1.5 %) |
| Prose words in the chapter sources (tables, figures, equations excluded) | 3813 | 4016 (+5.3 %) |
| Abstract words | 209 | 218 |

Prose words per chapter:

| Chapter | Original | Revised | Change |
|---|---|---|---|
| 01 Research scope | 334 | 276 | −17 % |
| 03 Literature review | 654 | 631 | −4 % |
| 06 Proposed architecture | 271 | 291 | +7 % |
| 09a Experimental methodology | 712 | 799 | +12 % |
| 09b Training, metrics, statistics | 581 | 769 | +32 % |
| 09c Results | 691 | 578 | −16 % |
| 09d Discussion and conclusions | 570 | 672 | +18 % |

The 10–20 % prose reduction was not reached. The introduction and the results became shorter. The methods and the discussion gained text that the corrections in Sections 4–5 require: symbol definitions, the different supports of the two coverage ratios, the bootstrap details, the three-class/acceptance distinction, the cost-model assumptions and the count-based model comparison. The report is two pages shorter because the threats list and the open-items table were merged and Tables 1, 2 and 12 were compacted.

## 2. Redundancy audit

Each topic now has one primary location:

- **Research questions:** Section 1.2 (Q1–Q4, each with its metric).
- **Prior work:** Section 2. Table 2 is the only comparison with prior studies, and the research gap refers to it.
- **Proposed architecture:** Section 3, marked as a design proposal that was not built. Sections 4–6 refer to it.
- **Mask generation and provenance:** Section 4.3.
- **Statistical method:** Section 4.7.
- **Measured outcomes:** Section 5 only.
- **Interpretation:** Section 6 only.

Removed or merged:

1. The numbered threats-to-validity list and the separate "Open items" table were merged into one Threat / Effect / Required-action table (Table 12).
2. Interpretive sentences moved from Results to Discussion: why mask agreement and specificity diverge without augmentation, and what the 0.990 white-light result does and does not show. The generalisation "parameter count does not predict CPU latency", drawn from three models, was removed.
3. The conclusions no longer repeat the required actions; they answer Q1–Q4 and point to Table 12.
4. Removed the AOI-survey sentence and the PatchCore sentence from the literature review; neither is used later.
5. The point that fluorescence ratios are not thickness measurements was made in Sections 1.1, 2.2 and 3. The Section 3 instance was removed. Section 1.1 states the limitation; Section 2.2 gives the physical reason and the metrology reference. Also removed the Section 2.1 sentence on project scope ("This project addresses only the first class …"), which Section 1.2 already covers.
6. Subsections "Formulation and pre-processing" and "Models and training" were merged into "Network training" (Section 4.5). "Metrics" became "Metrics and decision rules" and now also holds the decision definitions.
7. Removed the Section 2.3 sentence that only announced Table 2.
8. The discussion no longer repeats the ablation counts; it cites Tables 9–11.

## 3. Before/after examples

| Topic | Before | After |
|---|---|---|
| Specimen identity | "The last partial and the first proper UV photograph are 19 s apart, so the two UV coated conditions cannot be one board coated in between." | "Physical board identifiers were not recorded, so the number of distinct boards behind the photographs is unknown." |
| Images vs. boards | "classified 327 of 410 boards correctly … accepted 38 of 119 partially coated boards" | "assigned 327 of 410 images to the correct condition … accepted 38 of 119 partial images" |
| Equivalence from non-significance | "U-Net is preferred: it ties SegFormer in accuracy" | "the U-Net–SegFormer difference, +0.002 [−0.003, 0.006], is not resolved by these data" |
| Equivalence from non-significance | "Training from scratch is as good as ImageNet initialisation within the intervals." | "+0.024 [−0.035, 0.080] without pre-training (p = 0.38)" |
| Reference vs. ground truth | "inside the ground-truth board region" | "inside the reference board region"; masks are called "rule-generated reference masks" throughout |
| Mask agreement vs. accuracy | "Does a segmentation network reproduce the UV coating mask better than a threshold?" | "How closely do segmentation networks reproduce rule-generated reference masks of the coating, compared with threshold methods?" Section 4.3 adds: "agreement with them is not a measure of physical coating accuracy" |
| Unvalidated architecture as remedy | "The fix is in the decision variable: with a registered coating plan, the must-coat ratio C_R … replace global C." | "Whether the must-coat ratio C_R (Eq. 3) separates them requires the coating drawing and was not tested." |
| Latency claim | "DeepLabV3+ and U-Net meet a one-second budget" | "DeepLabV3+ and U-Net stay below 1 s at the 99th percentile … Image transfer, cropping, logging and the PLC handshake are not included" |
| Exclusive attribution | "the model can separate sessions without seeing coating" | "does not show that white light suffices: the white-light masks follow the folder, and each folder is one capture window with its own camera setting" |
| Heading | "Why a 0.96 segmentation gives a one-in-three partial escape" | "Mask agreement and acceptance" |
| Filler | "It is important to note that fluorescence itself cannot estimate coating thickness …" | "Fluorescence does not measure coating thickness, curing state, long-term protection or adhesion." |
| Board identity assumed | "Consecutive photographs of one board are 2–3 s apart" | "Consecutive photographs are typically 2–3 s apart" |

## 4. Mathematical corrections

| Item | Correction |
|---|---|
| Otsu (Eq. 7) | Defined the total mean μ_T = μ(255), the 7×7 Gaussian-blurred green channel g, and v (maximum over the blurred channels). |
| Label rule (Eq. 8) | Rewritten to match the generation code: 3×3 morphological opening of both classes; absent requires v ≥ 55 (dark pixels ignored); glare measured on the unblurred green channel ≥ 250; edge band 1–4 % of the short side, which varied between passes. The original form \|g − t*\| ≤ δ ∨ … did not represent the opening or the dark-pixel rule. |
| Coverage (Eq. 15) | Ĉ is computed over the non-padding region V_i and therefore includes pixels that are ignored in the reference. C uses only reference pixels labelled 1 or 2. The supports are now stated. |
| Bootstrap (Eq. 19) | ∪ → ⊎ (multiset union; duplicate groups kept). B = 2000 stated. Resamples with an undefined statistic are discarded. p = min{1, 2 min(Pr*[Δ* ≤ 0], Pr*[Δ* ≥ 0])}, with p < 0.001 meaning that no resample crossed zero. With 15 clusters the intervals are approximate, and no multiplicity correction is applied. |
| d′ (Eq. 21) | Signed difference instead of an absolute value. Computed from unrounded moments; the value with sample SDs (0.638) is given. Φ(−d′/2) = 0.374, previously printed as 0.375, is now written ≈ 0.37. |
| AUC (Eq. 21) | Added the ½·1[C_j = C_i] tie term (one tied pair); the value 0.658 is unchanged. |
| Risk(ρ) (Eq. 18) | Written in set notation with ĉ_i ≠ c_i; U_i is averaged over the predicted board inside V_i. |
| Decisions (Eqs. 16–17) | Defined three-class accuracy and the binary acceptance decision separately (NOK = positive class). Noted that macro-F1 does not encode the cost of a wrong acceptance. |
| Cost (Eq. 22) | Added the consistency condition ρ = π(1 − a_N) + (1 − π)(1 − a_P) and the error-free-review assumption; the cost is per inspected board. |
| Design effect (Eq. 23) | Stated the assumptions: equal m per board and a common within-board correlation. |
| Letterbox (Eq. 10) | ⌊·⌉ → round(·). |
| Flat-field (Eq. 2) | Defined ε, the mean of (F − D) and the capture conditions of F. |
| Folds (Eq. 9) | Defined rank_f and F_k; the training set is written as a union instead of "the other three". |
| Soft threshold (Eq. 12) | Units of T stated (grey levels). The baselines use the reference board outline, and the global baseline is scored against masks built from a similar threshold. |
| Loss (Eq. 13) | Stated that the soft Dice term uses linear denominator terms and smoothing 1; the V-Net formulation squares the denominator terms. |
| Sampling (Eq. 5) | L = 70 mm is marked as uncalibrated. The letterbox is height-bound for 99 % of images (aspect ratios 1.46–2.05 against a canvas ratio of 2). |

## 5. Data corrections and added analyses

- **Table 10 specificity:** the original rounded two values up. They were recomputed from the pooled out-of-fold predictions: no pre-training 94/134 = 0.7015 → .701 (was .702); cross-entropy only 81/134 = 0.6045 → .604 (was .605).
- **New post-hoc comparisons:** paired cluster-bootstrap differences in three-class accuracy against E1 for the three E5 variants (same procedure: B = 2000, seed 0, 15 UV groups), computed from the stored per-image predictions. They are reported in Section 5.4 and were not part of the original results tables.
- **Review workload by ρ** (Figure 10b and Section 5.3): counted from the stored per-image entropies and decisions.
- **Table 9:** added counts of uncoated accepted, partial accepted, proper rejected and partial among accepted, taken from the pooled confusion matrices.
- **Table 4:** added the capture window per folder (from EXIF timestamps) and the imported counts.
- **Unchanged:** no training run was repeated and no stored metric was edited.

## 6. Citation corrections

| Reference | Change | Basis |
|---|---|---|
| IPC-CC-830C | Year 2019 → 2018, note "Published December 2018" | Standards-store record (December 2018); IPC's shop lists 15 Jan 2019 as release date |
| IPC-A-610J | "changed the criteria" → "clarified the conformal-coating criteria for voids and bubbles" | IPC news release, 8 April 2024 ("Conformal coating – clarified voiding/bubbles"); URL moved to electronics.org |
| Wang et al. 2025 | "12 % relative gain for …" → "report 12 % better detection of small bubbles than the original YOLOv8; the abstract does not name the metric"; Table 2: "Metric and sample counts not stated in the abstract" | Springer abstract (LNNS, CoMeSySo 2024, pp. 555–564) |
| ImageNet normalisation constants | Cited to segmentation_models_pytorch (which supplies them) instead of the ImageNet dataset paper | smp 0.6.0 encoder settings |
| ONNX Runtime / OpenVINO | Removed from the full-cycle timing requirement, which they do not support; the entries stay in the bibliography but are not cited | — |
| segmentation_models_pytorch | Version 0.6.0 confirmed | Training environment record |
| Dice loss | V-Net cited only for the difference in formulation | Milletari et al. 2016 |

No reference, DOI or page number was added without a publisher or indexing record.

## 7. Figures

- **Figure 7:** regenerated by running the fold-0 U-Net checkpoint on the same four test images. Each title gives Ĉ, the resulting decision and whether it is correct (t_hi = 0.55 on fold 0). The four decisions agree with the stored per-image predictions. The legend now includes agreement and ignored pixels, and the labels are larger.
- **Figure 8:** regenerated from the stored out-of-fold predictions:
  - one panel per method;
  - marker shape and colour per true condition;
  - class counts in the legend.
- **Figure 10:** new figure from the stored predictions.
  - (a) Error of the automatic decisions against ρ for four methods.
  - (b) U-Net: images reviewed, images accepted automatically, partial images among those accepted, and proper images rejected automatically.

  This shows the relationship between review and acceptance that the original single error curve did not.
- **Short captions:** added for the list of figures and list of tables (pages 4–5).
- **Confidentiality:** DUT figures remain obscured (green channel, 10× pixelation, blur, false colour).

## 8. Layout

- **Template:** KTU template unchanged; each section starts on a new page.
- **Page 4** (list of figures): long caption entries replaced by short captions.
- **Page 10:** architecture equations, Table 3 and the validation requirements, followed by the section break.
- **Page 16:** metrics and decision rules.
- **Page 24:** threats table and conclusions.
- **Float order:** Table 2 moved next to its first reference. Figure 8 and Table 9 stay within one page of their first reference.

## 9. Validation

| Check | Result |
|---|---|
| `pdflatex` ×3 + `bibtex` (MiKTeX) | 28 pages; 0 overfull boxes; 0 undefined references or citations |
| `tools/check_study.py` | OK: 74 bibliography entries, 41 cited keys, 8 chapter files |
| `tools/audit_review.py` | exit 0 (its `REVIEW_AUDIT.md` output restored afterwards) |
| `lacheck` | Two warning types, both false positives: a question mark ending a sentence, and leading-dot decimals in tables |
| Phrase lint (filler phrases, em dashes, contractions, repeated openings) | 0 hits; remaining matches are substrings (e.g. "every", "landscape") |
| Visual inspection | All 28 pages rendered and inspected; Figures 7, 8 and 10 inspected at 130 dpi |
| Reference repositories (humanizer, proselint, textidote, Paper-Linter) | Rule lists read and applied manually; no third-party code executed |

## 10. Remaining limitations

- Prose is 5 % longer than the original (Section 1).
- **Masks:**
  - The edge-band width varied between generation passes, so the final masks cannot be regenerated exactly from Eq. 8 alone.
  - The stored masks are the reference.
- **Intervals:**
  - Intervals for specificity and partial acceptance are not reported, because many resamples lack a class.
  - Only three-class accuracy has intervals at the acceptance level.
- Entropy-based review was not compared with the simpler margin |Ĉ − t_hi|.
- The physical scale (L = 70 mm) is an assumption.
- The questions in `AUTHOR_QUESTIONS.md` are unresolved. The text states each gap instead of filling it.
- `README.md` in this folder still describes the earlier working manuscript (status 2026-10-23, "70×70 mm PCBs") and was not edited.
- The GitHub Actions workflow builds only on `research/uv-cci-comprehensive-study-2026`; the committed `main.pdf` on this branch was built locally with MiKTeX.
