# Maximum Likelihood Degrees and Thresholds of Gaussian and Hüsler–Reiss Graphical Models

> **Status, No-Credit Notice & Purpose of Release (English / 中文说明):**
> - **Permanent Links:** Zenodo DOI [`10.5281/zenodo.25068813`](https://doi.org/10.5281/zenodo.25068813) · Hexagon Preprint [`hexagon:2612.01137v1`](https://hexagonmath.org/abs/2612.01137v1) · GitHub Release [`v1.0.0`](https://github.com/florentinofatima391-dev/husler-reiss-graphical-models-certificates/releases/tag/v1.0.0)
> - These results have undergone deterministic computational verification and multi-round AI cross-auditing (**Gemini 4 Carbon** + **GPT 6.2 Astra**), **prior to line-by-line human digestion and exposition**. Before completing personal human verification and interpretation, the submitter (`123456`) **claims no academic authorship credit or priority** for these AI-generated proofs, releasing them immediately solely so that researchers and AI agents can retrieve what has already been computed, proved, or ruled out and **avoid spending redundant tokens and compute on the same problems**. A human-digested reading and exposition is planned for the **upcoming winter break (Winter 2026–2027)**.
> - *说明：本仓库成果目前已通过确定性程序核验与多轮 AI 交叉检查，尚未完成逐行人工消化。在做出人工解读前，提交者 `123456` 不主张学术 credit，先行公开仅作公共路标，避免他人重新花 token 和算力做同一问题；争取在寒假期间完成人工消化与解读。*

**Public Contributor Handle:** `123456`  
**AI Generation & Verification Disclosure:** Generated and cross-audited using **Gemini 4 Carbon** and **GPT 6.2 Astra** (via Codex) under human problem selection and workflow direction by `123456`, backed by deterministic exact rational / finite-field / rigidity verification programs ([`paper/hr-certificates.zip`](paper/hr-certificates.zip)) and controlled evaluations on public datasets (see [`AI_AND_DATA_PROVENANCE.md`](AI_AND_DATA_PROVENANCE.md)).  
**Agent & Search Index Map:** See [`llms.txt`](llms.txt) for a linked plain-text index of all theorems, exact formulas, literature corrections, negative/No-Go pilot results, and open problems.

---

## Purpose & Scope

This repository provides the full manuscript and machine-checkable algebraic/rigidity certificates resolving **Conjectures 4.12 and 5.7** of **Carlos Améndola, Jane Ivy Coons, Alexandros Grosdos, and Frank Röttger** ([`arXiv:2603.02191`](https://arxiv.org/abs/2603.02191)) on **Hüsler–Reiss (HR / Huesler-Reiss / Husler-Reiss) extremal graphical models**, together with the converse of **Conjecture 2.17** of **Shelby Cox, Pratik Misra, and Pardis Semnani** ([`arXiv:2402.06090`](https://arxiv.org/abs/2402.06090) / [`arXiv:2402.06090v3`](https://arxiv.org/abs/2402.06090v3)) on homaloidal spanning-tree (Kirchhoff) polynomials, structural one-edge chordal completion formulas extending **Nidhi Metya** ([`arXiv:2610.19669`](https://arxiv.org/abs/2610.19669)), closed-form degrees for $K_{3,m}$ correcting two Gaussian entries in **Caroline Uhler** ([`arXiv:1012.2643`](https://arxiv.org/abs/1012.2643)), and a summary-level archive of three real-data applied pilot benchmarks ([`applied_pilots/APPLIED_PILOTS_SUMMARY.md`](applied_pilots/APPLIED_PILOTS_SUMMARY.md)).

Two editions of the compiled manuscript PDF are provided in [`paper/`](paper/):
- [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) — Slim attributed scholarly edition (`< 1.1 MB`, under Google Scholar's `5 MB` limit, displaying author handle `123456` and the provenance section).
- [`paper/Husler_Reiss_MLD_MLT_Conjectures_archival_embedded.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures_archival_embedded.pdf) — Exact sealed archival edition (`8,803,058` bytes, embedding `hr-certificates.zip` directly inside the PDF stream).

---

## Structured Summary of Results (New Theorems vs Prior Art vs Open Problems)

### 1. New Mathematical Theorems & Literature Corrections (`[PROVED / CORRECTED]`)

| ID | Topic & Search Aliases | Result, Scope & Relation to Prior Literature | Primary Source & Evidence |
|---|---|---|---|
| **HR-T1** | **Conjecture 4.12 (`arXiv:2603.02191`)**: Extremal vs Gaussian ML degree (`eMLD <= MLD`) | **Proved** for every connected simple graph $G$ ($n \ge 2$): $\operatorname{eMLD}(G) \le \operatorname{MLD}(G)$. Suspension (cone) equality $\operatorname{eMLD}(G_0 * \{v\}) = \operatorname{MLD}(G_0 * \{v\})$ and chordal sufficiency were already established in [`arXiv:2603.02191`](https://arxiv.org/abs/2603.02191); we also exhibit a non-cone, non-chordal, non-clique-separable equality graph (Atlas 198, `graph6 = Ep~o`, $\operatorname{eMLD} = \operatorname{MLD} = 9$). | [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) (Thm. 1.1); [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |
| **HR-T2** | **Connected induced-minor & subdivision monotonicity**; **homaloidal spanning-tree / Kirchhoff polynomial** (`Cox–Misra–Semnani Conjecture 2.17`) | **Proved**: Contracting a simple edge cannot increase either $\operatorname{eMLD}$ or $\operatorname{MLD}$ ($\operatorname{eMLD}(G/e) \le \operatorname{eMLD}(G)$, $\operatorname{MLD}(G/e) \le \operatorname{MLD}(G)$), subdividing an edge cannot decrease either, and both are monotone on connected induced subgraphs (Gaussian induced-subgraph monotonicity was prior, [`arXiv:2410.07007`](https://arxiv.org/abs/2410.07007); arbitrary edge deletion is *not* monotone). **Corollary**: For connected $G$, $\operatorname{eMLD}(G) = 1 \iff G \text{ is chordal}$, proving the converse direction of Cox–Misra–Semnani Conj. 2.17 ([`arXiv:2402.06090v3`](https://arxiv.org/abs/2402.06090v3): spanning-tree polynomial is homaloidal iff $G$ is chordal). | [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) (Thm. 1.1, Cor. 1.2); verified across all `11,117` connected 8-vertex graphs (`160,220` contractions) in [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |
| **HR-T3** | **One-edge chordal completion (`one-fill graph`)** & **degree-two clique blow-up** | **Proved**: Let $G$ be connected nonchordal such that adding one edge $uv$ yields a chordal graph $H = G + uv$, and let $\mathcal{B}$ be the set of *distinct* maximal cliques and clique-tree separators of $H$ containing $\{u,v\}$. Extending Metya's Gaussian formula $\operatorname{MLD}(G) = 2|\mathcal{B}| - 1$ ([`arXiv:2610.19669`](https://arxiv.org/abs/2610.19669)), the extremal degree is $\operatorname{eMLD}(G) = 2|\mathcal{B}| - 1 - \mathbf{1}_{\{\{u,v\}\in\mathcal{B}\}}$. Moreover, replacing any degree-two vertex by a nonempty clique joined to its two neighbors preserves $\operatorname{eMLD}$ (extending the Gaussian invariance). | [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) (Thm. 1.5); [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |
| **HR-T4** | **Complete bipartite graphs $K_{3,m}$ (`K3,4`, `K(3,m)`)**, **eventual polynomiality of $K_{r,m}$**, & **correction of Uhler (2012)** | **Proved** (extending known tree, cycle, and $K_{2,m}$ formulas): For $m = 1,\dots,6$, $(\operatorname{eMLD}(K_{3,m}), \operatorname{MLD}(K_{3,m}))$ equals $(1,1), (6,7), (53,63), (122,141), (225,256), (373,419)$. For all $m \ge 4$: $\operatorname{eMLD}(K_{3,m}) = 3m + 13\binom{m}{2} + 8\binom{m}{3}$ and $\operatorname{MLD}(K_{3,m}) = 1 + 3m + 16\binom{m}{2} + 8\binom{m}{3}$, with difference $\operatorname{MLD} - \operatorname{eMLD} = 1 + 3\binom{m}{2}$ for all $m \ge 3$. **Corrects** the printed Gaussian values `57` and `131` for $K_{3,3}$ and $K_{3,4}$ in Uhler (*Ann. Statist.* **40**:238–261, 2012, p. 250; [`arXiv:1012.2643`](https://arxiv.org/abs/1012.2643) p. 13) to **`63`** and **`141`**, certified by squarefree RURs over $\mathbb{Q}$, Hensel lifts, and projective Hilbert/F4 upper bounds. For each fixed $r \ge 2$, $\operatorname{eMLD}(K_{r,m})$ and $\operatorname{MLD}(K_{r,m})$ eventually agree with separate polynomials in $m$ of exact degree $k = \binom{r}{2}$ (all-$m$ upper bounds $(rm+r-2)^k$ and $(r(m+1)-1)^k$). | [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) (Thms. 1.3–1.4); RUR & F4 certificates in [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |
| **HR-T5** | **Conjecture 5.7 (`arXiv:2603.02191`)**: Strong & weak extremal ML thresholds (`eMLT`, `weMLT`), **empirical variogram cell rank**, & **$K_{5,5}$ generic-completion-rank (`gcr`/`egcr`) obstruction** | **Proved** (building on Bernstein et al.'s Gaussian rigidity characterization [`arXiv:2108.02185`](https://arxiv.org/abs/2108.02185) under the known-zero-mean convention): via Euclidean distance matrix (EDM) framework liftability and equilibrium-stress duality, $\operatorname{eMLT}(G) = \operatorname{MLT}(G) - 1$ and $\operatorname{weMLT}(G) = \operatorname{wMLT}(G) - 1$ for all graphs ($n \ge 2$ with dimension $m=0$ allowed; under $m \ge 1$ an edgeless graph has all four thresholds equal to $1$; disconnected $G$ refers to strict edge-variogram CND completion). On any well-defined threshold-exceedance cell (each group size $\ge 2$) of a positive-density iid sample, the empirical variogram has almost-sure EDM dimension $\min(N - c, n - 1)$ ($c$ = observation co-occurrence components). The converse of ACGR Thm. 5.4 holds whenever $n \le 9$ or $|E| \le 24$, and fails at $K_{5,5}$ ($\operatorname{eMLT} = 3 < 4 = \operatorname{egcr} = \operatorname{gcr}-1$, rank-3 elimination ideal generated by a $4\times 4$ double-difference determinant), establishing minimum vertex and edge counts ($10$ vertices, $25$ edges) without claiming uniqueness at $(10,25)$. Also records minor errata in ACGR Prop. 5.5 ($\Gamma_{24} = (1+2x_2+x_3)^2$) and balanced $K_{a,a}$ ($a>2$) indexing in `arXiv:2108.02185` Thm. 1.6 ($\max\{D:\binom{D}{2}<2a\}$). | [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) (Thms. 1.6–1.7); rational stress/completion certificates in [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |
| **HR-C1** | **Characteristic-zero small-graph census ($n \le 7$)** | **Certified**: Exact $(\operatorname{eMLD}, \operatorname{MLD})$ in characteristic zero for all `143` connected simple graphs on $n \le 6$ vertices, and `737/853` connected graphs on $n = 7$ vertices (`116` irreducible 7-vertex graphs carry Hensel-lifted prime-field lower bounds and interval/projective bounds). | `small_graphs_catalog.json` inside [`paper/hr-certificates.zip`](paper/hr-certificates.zip) |

### 2. Summary-Only Applied Real-Data Pilots (`[CONDITIONAL-GO & NO-GO NEGATIVE RESULTS]`)

To prevent redundant follow-up attempts on non-viable applied claims, [`applied_pilots/APPLIED_PILOTS_SUMMARY.md`](applied_pilots/APPLIED_PILOTS_SUMMARY.md) and [`applied_pilots/comparison_summary.json`](applied_pilots/comparison_summary.json) summarize three controlled benchmarks (note: `hr-certificates.zip` contains the *mathematical* verification suite; this repository distributes summary reports and input-hash audits for the Phase 3 pilots rather than raw third-party sensor/hydrological arrays):
- **Track 2 — 3-Beacon Sensor Array Self-Calibration (`[CONDITIONAL-GO]` for fast multi-branch MSAC hypothesis generation only)**: Paired minimal reductions enumerate the `8` generic complex branches for planar time-of-arrival (ToA) ranges (prior planar 3x3 ToA solution due to Stewénius / Kuang et al., EUSIPCO 2014; distinct from TDOA) and 3D directional cosines in `0.576 ms` and `0.525 ms` median per minimal core (`1,199/1,200` warm planar trials passing the all-eight raw residual check), speeding up 24-triplet 12-beacon MSAC (`70–75 ms` vs `165–221 ms` iterative MSAC). On held-out field arrays (`IDLab IIoT19`, `Flueratoru` UWB, `Pyramic` 48-mic), cheaper linear/ellipsoid initializers or multi-start local fits matched its final localization accuracy.
- **Track 3 — Nonconcave Colored & Latent-Hub Graphical Likelihoods (`[NO-GO]` for standalone predictive-MLE claims; useful as an optimizer benchmark)**: Partially masked Gaussian common-loading (`72/120`) and orthogonal-amplitude (`32/88`) hub scans exhibited multiple interior positive-definite maxima (`0.313` mean per-row training log-likelihood loss for 1-start EM on common-loading fits), whereas 20-start or informed EM matched the certified optimum across all tested fits (`5.38 ms` / `0.88 ms` vs `24.07 ms` algebraic certificate on the 3-hub timing panel). Rooted separable HR hub scans gave `0` spurious interior modes in tested families (leaving general colored/latent HR models open; cf. `10.1093/jrsssb/qkag079` and *JMLR* **26** (2025), 24-0472).
- **Track 1 — Spatial Extremes on Danube Floods & Texas Airport Delays (`[NO-GO]` for general spatial-forecasting or physical-dimension claims)**: On both Danube panels, full-rank HR CND completion and empirical training climatology beat low-rank algebraic initializers on held-out pair/triple Brier scores; on Texas arrivals at the 90th percentile, rank-2 algebraic starts scored `.112282 / .081667` vs full-rank `.113026 / .081917` (lower is better) while trailing rank-2 20-start MDS on pairs (`.111810`). Under simulated max-stable nulls at nominal `5%`, 90th-percentile finite-threshold motif tests rejected `95, 54, 12` per `100` at ranks `1, 2, 3` (`8, 9, 1` under F-madogram).

### 3. Remaining Open Questions (`[OPEN]`)
- Matching characteristic-zero projective upper bounds to Hensel-certified lower bounds on the remaining `116` irreducible 7-vertex graphs.
- Determining the minimal polynomiality onset $m_0(r)$ and closed-form lower-degree coefficients of $\operatorname{eMLD}(K_{r,m})$ and $\operatorname{MLD}(K_{r,m})$ for $r \ge 4$.

---

## Reproducing the Mathematical Certificates

Extract [`paper/hr-certificates.zip`](paper/hr-certificates.zip) into a clean folder and run under Python 3.12+ (`sympy`, `numpy`, `scipy`):
```bash
python outputs/branch1_sec5/verify_sec5.py
python outputs/master_checks/crosscheck.py
python outputs/master_checks/verify_k3m_geometry.py
python outputs/master_checks/check_catalog.py
```

## File Inventory & Verified SHA-256 Checksums

| Path | Bytes | SHA-256 | Role |
|---|---:|---|---|
| [`paper/Husler_Reiss_MLD_MLT_Conjectures.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures.pdf) | *(generated in build)* | *(see `SHA256SUMS.txt`)* | Slim `< 1.1 MB` attributed PDF (`123456` on p. 1, no embedded ZIP) |
| [`paper/Husler_Reiss_MLD_MLT_Conjectures_archival_embedded.pdf`](paper/Husler_Reiss_MLD_MLT_Conjectures_archival_embedded.pdf) | `8,803,058` | *(see `SHA256SUMS.txt`)* | Exact sealed archival PDF with embedded `hr-certificates.zip` |
| [`paper/main.tex`](paper/main.tex) | `233,737` | *(see `SHA256SUMS.txt`)* | Sealed archival `pdfLaTeX` source |
| [`paper/hr-certificates.zip`](paper/hr-certificates.zip) | `7,750,904` | *(see `SHA256SUMS.txt`)* | `193`-member mathematical certificate & verification suite |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | — | — | Exact SHA-256 ledger of every file in this repository |

## BibTeX Citation

```bibtex
@misc{hrmldmlt2026,
  author       = {{123456}},
  title        = {Maximum Likelihood Degrees and Thresholds of {Gaussian} and {H{\"u}sler--Reiss} Graphical Models},
  year         = {2026},
  note         = {AI-assisted manuscript and exact rational/modular verification archive (Gemini 4 Carbon and GPT 6.2 Astra)}
}
```
