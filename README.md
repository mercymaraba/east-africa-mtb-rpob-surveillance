# Genomic Surveillance of *Mycobacterium tuberculosis* *rpoB* Variants and Molecular Diagnostic Blind Spots in East Africa

A reproducible Python bioinformatics pipeline profiling *rpoB* mutation diversity, lineage distribution, and molecular diagnostic blind spots across **1,080 *Mycobacterium tuberculosis* genomes** from **Kenya, Uganda, and Tanzania** using the curated **Afro-TB dataset** (Springer Nature Figshare, DOI: `10.6084/m9.figshare.21803712`).

---

## Background & Clinical Relevance
Frontline molecular diagnostics across East African tuberculosis reference laboratories—including **GeneXpert MTB/RIF Ultra** and line probe assays (LPAs)—infer rifampicin resistance by probing the **81-bp Rifampicin Resistance-Determining Region (RRDR)** of the *rpoB* gene (`NC_000962.3: 761082–761162`, spanning *M. tuberculosis* H37Rv codons `426–452`).

Two distinct mechanisms can drive diagnostic discordance in clinical practice:
1. **Genotypic Probe Blind Spots (Outside RRDR):** High-confidence resistance mutations located upstream or downstream of the RRDR (such as `p.Val170Phe` at codon 170) evade RRDR-restricted molecular probes entirely.
2. **Phenotypic Discordance / Borderline Mutations (Inside RRDR):** Disputed mutations at the RRDR margins (such as `p.Leu452Pro` at codon 452) are captured by RRDR probes but frequently test susceptible on standard phenotypic culture methods.

---

## Dataset, Quality Control & Methodology
1. **Cohort Filtering:** Master metadata (`0-StartHERE_Afro-TB.xlsx`, `n = 13,753` African genomes) was filtered to East African isolates from **Tanzania (`n = 550`)**, **Uganda (`n = 490`)**, and **Kenya (`n = 40`)**, totaling **1,080 genomes**.
2. **Targeted *rpoB* Extraction:** H37Rv-aligned, SnpEff-annotated VCF files (`AFRO_TB_ANNOTATION_VCF`) were parsed across the full *rpoB* coding sequence (`NC_000962.3: 759807–763325`), yielding `1,309` raw variant calls across `717` samples (saved in `East_Africa_rpoB_All_Variants.csv`).
3. **Functional & Quality-Control Filtering:**
   * **Synonymous Filtering:** Excluded `976` silent phylogenetic calls (such as the Lineage 4 marker `p.Ala1075Ala`), leaving `333` non-synonymous calls across `280` samples.
   * **Essential-Gene Artefact Removal:** Excluded `1` nonsense call (`ERR040123`, `p.Ser450*`, `POS 761155`) because premature truncation of the essential RNA polymerase β-subunit (*rpoB*) is biologically non-viable.
   * **Read Depth & Mapping Quality Floor:** Applied `DP >= 10` and `MQ >= 30`, removing `23` low-depth missense calls (`DP = 1–9`) to retain **`309` high-confidence missense calls across `262` isolates** (`East_Africa_rpoB_Diagnostic_Context.csv`).
4. **Diagnostic Stratification & Resistance Validation:** Each QC-passed missense call was classified relative to the 81-bp RRDR (`761082–761162`, codons `426–452`) and cross-referenced against Afro-TB's curated `Drug` resistance labels (`Sensitive`, `MDR`, `Other*`):
   * **Inside RRDR (`761082–761162`):** Within the target window of standard RRDR molecular probes (canonical and borderline RRDR codons).
   * **Co-occurring Non-RRDR:** Secondary variants outside the RRDR in isolates that *also* carry an RRDR mutation (consistent with secondary fitness compensation).
   * **Solo Non-RRDR:** Variants in isolates carrying *no* RRDR mutation, validated against Afro-TB resistance classifications to separate true non-RRDR resistance from benign sub-lineage polymorphisms.

---

## Key Results

### Summary by Country and Diagnostic Context (`n = 309` QC-Passed Missense Calls Across `262` Isolates)

| Country | Genomes Analyzed | Inside RRDR (`761082–761162`) | Co-occurring Non-RRDR (Compensatory) | Solo Non-RRDR (Calls / Isolates) | Total QC-Passed Calls |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Uganda** | 490 | 139 | 17 | 5 calls in 4 isolates | **161** |
| **Tanzania** | 550 | 101 | 16 | 12 calls in 12 isolates | **129** |
| **Kenya** | 40 | 19 | 0 | 0 calls in 0 isolates | **19** |
| **Total** | **1,080** | **259 (83.8%)** | **33 (10.7%)** | **17 calls in 16 isolates (5.5%)** | **309 (100%)** |

### Major Findings
* **Genotypic vs. Phenotypic Failure Modes Inside the RRDR (`259/309`, 83.8%):** RRDR calls were dominated by **`p.Ser450Leu`** (`n = 167`), **`p.Asp435Val`** (`n = 17`), and **`p.His445Tyr`** (`n = 14`). Additionally, one Tanzania Lineage 3 isolate (`ERR3077970`) carried **`p.Leu452Pro`** (`c.1355T>C`, `POS 761161`, codon 452) at the final codon of the RRDR. p.Leu452Pro is a recognized borderline resistance mutation that is captured by molecular probes but frequently tests susceptible on phenotypic culture; in this cohort, however, the isolate is classified MDR, so genotype and phenotype agreed.

* **Putative Compensatory Evolution (`33/309`, 10.7%):** Non-RRDR variants including **`p.Val534Ala`** (Tanzania, Lineage 3, `n = 7`), **`p.Val496Met`** (Uganda, Lineage 3, `n = 6`), and **`p.Glu481Ala`** (Tanzania, Lineage 4, `n = 5`) co-occurred exclusively alongside RRDR mutations.
* **Standalone Non-RRDR Variants (`17 calls in 16 isolates`, 5.5%) & Metadata Validation:**
  * **Confirmed Non-RRDR MDR Blind Spot (`1/16` isolates):** **`ERR040132`** (Uganda, Lineage 4) carried **`p.Val170Phe`** (`c.508G>T`, `POS 760314`, alongside `p.Arg827Cys`, `c.2479C>T`) without any RRDR mutation and is classified as **`MDR`** in Afro-TB—confirming a genuine RRDR-probe blind spot invisible to standard RRDR-restricted assays.
  * **Benign / Non-MDR Polymorphisms (`15/16` isolates):** Cross-referencing Afro-TB resistance labels confirmed that `14/16` solo non-RRDR isolates—including all carriers of **`p.Asp634Gly`** (`n = 5`, Tanzania L4), **`p.Ser61Leu`** (`n = 3`, Tanzania L4), **`p.Cys701Ser`** (`n = 2`, Tanzania L4), and **`p.Glu956Asp`** (`n = 2`, Uganda L4)—are classified as **`Sensitive`**, while `SRR12634557` (`p.Val113Ile`, Uganda L4) is classified as **`Other*`** (non-MDR resistance), distinguishing neutral sub-lineage polymorphisms from missed rifampicin resistance.

---

## Repository Files
* `East_Africa_rpoB_Analysis.ipynb` — Complete reproducible Google Colab / Jupyter analysis notebook.
* `East_Africa_rpoB_All_Variants.csv` — Full pre-filtered dataset (`1,309` *rpoB* calls across `717` East African samples, including synonymous calls and QC metrics `DP`/`MQ`).
* `East_Africa_rpoB_Diagnostic_Context.csv` — Final QC-passed missense dataset (`309` calls across `262` isolates) annotated with `Nucleotide_Change`, `In_RRDR`, `Mutation_Context`, and Afro-TB `Drug` resistance status.
* `East_Africa_rpoB_Summary_Panels.png` — Two-panel summary of diagnostic classification and lineage distribution.
* `East_Africa_rpoB_Top10_Chart.png` — Top 10 QC-passed *rpoB* missense mutations by country.

---

## Limitations & Scope
* **Small Kenyan Sample Size:** Kenya contributed `40` genomes (`19` QC-passed missense calls) compared to `550` from Tanzania and `490` from Uganda; Kenyan counts are descriptive and cannot support standalone national prevalence estimates.
* **Metadata-Derived Resistance Labels:** Resistance classifications (`Sensitive`, `MDR`, `Other*`) rely on Afro-TB's curated resistance annotations rather than raw minimum inhibitory concentration (MIC) values.
* **Dataset Cutoff:** Afro-TB compiles public sequence archives up to its 2023 publication and reflects historical surveillance cohorts.

---

## Visualizations

### Diagnostic Classification & Lineage Distribution
![East Africa rpoB Summary Panels](./East_Africa_rpoB_Summary_Panels.png)

### Top 10 QC-Passed *rpoB* Missense Mutations by Country
![Top 10 Non-Synonymous rpoB Mutations](./East_Africa_rpoB_Top10_Chart.png)

---

## Reproducibility & Usage

1. Clone this repository and install dependencies:

   ```bash
   git clone https://github.com/mercymaraba/east-africa-mtb-rpob-surveillance.git
   cd east-africa-mtb-rpob-surveillance
   pip install -r requirements.txt
   ```
   
2. Open `./East_Africa_rpoB_Analysis.ipynb` in Google Colab or Jupyter Notebook. The notebook queries the Figshare v2 API (`article 21803712`), extracts the East African subset directly from the archive without unpacking all 13,753 VCFs to permanent storage, and regenerates all summary tables and figures.

---

## Data Source & Citation
Laamarti, M., El Fathi Alaoui, Y., El Fermi, R., Daoud, R., & El Allali, A. (2023). *Afro-TB dataset as a large scale genomic data of Mycobacterium tuberculosis in Africa*. Scientific Data / Figshare. DOI: `10.6084/m9.figshare.21803712`
