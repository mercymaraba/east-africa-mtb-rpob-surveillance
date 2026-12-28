# Genomic Surveillance of *Mycobacterium tuberculosis* *rpoB* Variants and Molecular Diagnostic Blind Spots in East Africa

A reproducible Python bioinformatics pipeline profiling *rpoB* mutation diversity, lineage distribution, and potential rapid molecular diagnostic blind spots across **1,080 *Mycobacterium tuberculosis* genomes** from **Kenya, Uganda, and Tanzania** using the curated [Afro-TB dataset](https://doi.org).

---

## Background & Clinical Relevance
Frontline molecular diagnostics across East African tuberculosis reference laboratories—including **GeneXpert MTB/RIF Ultra** and line probe assays (LPAs)—infer rifampicin resistance by probing the **81-bp Rifampicin Resistance-Determining Region (RRDR)** of the *rpoB* gene (`NC_000962.3: 761080–761160`). 

However, resistance-conferring mutations located **outside the RRDR** or at **borderline codons** can produce false-negative or discordant results, delaying appropriate multidrug-resistant TB (MDR-TB) therapy. This project quantifies the regional balance between canonical RRDR variants, putative compensatory mutations, and standalone non-RRDR probe blind spots across East Africa.

---

## Dataset & Methodology
1. **Cohort Filtering:** Master metadata (`0-StartHERE_Afro-TB.xlsx`, `n = 13,753` African genomes) was filtered to East African isolates from **Tanzania (`n = 550`)**, **Uganda (`n = 490`)**, and **Kenya (`n = 40`)**, totaling **1,080 genomes**.
2. **Targeted *rpoB* Variant Extraction:** H37Rv-aligned, SnpEff-annotated VCF files (`AFRO_TB_ANNOTATION_VCF`) were parsed programmatically across the full *rpoB* coding locus (`NC_000962.3: 759807–763325`).
3. **Synonymous Filtering:** Silent phylogenetic markers (such as the Lineage 4 marker `p.Ala1075Ala`) were removed to isolate protein-altering mutations.
4. **Diagnostic Context Stratification:** Each protein-altering call was classified into one of three functional categories:
   * **Inside RRDR (`761080–761160`):** Reliably detected by standard RRDR molecular probes.
   * **Co-occurring Non-RRDR:** Secondary variants outside the RRDR occurring in isolates that *also* harbor a canonical RRDR mutation (consistent with secondary fitness compensation).
   * **Solo Non-RRDR (Probe Blind Spot):** Variants in isolates carrying *no* canonical RRDR mutation, representing potential false-negative risks for RRDR-restricted assays.

---

## Key Results

Across **1,080 East African genomes**, **717** carried *rpoB* variants (`1,309` total calls), yielding **333 protein-altering *rpoB* mutations across 280 isolates**.

### Summary by Country and Diagnostic Context

| Country | Genomes Analyzed | Inside RRDR | Co-occurring Non-RRDR (Compensatory) | Solo Non-RRDR (Blind Spot Risk) | Total Protein-Altering Calls |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Uganda** | 490 | 141 | 17 | 5 | **163** |
| **Tanzania** | 550 | 117 | 18 | 13 | **148** |
| **Kenya** | 40 | 21 | 1 | 0 | **22** |
| **Total** | **1,080** | **279 (83.8%)** | **36 (10.8%)** | **18 (5.4%)** | **333 (100%)** |

### Major Findings
* **Canonical RRDR Dominance (`83.8%`):** Mutations inside the RRDR were driven primarily by **`p.Ser450Leu`** (`n = 183`: Uganda `90`, Tanzania `85`, Kenya `8`), followed by **`p.His445Tyr`** (Tanzania `10`), **`p.Asp435Val`** (Uganda `10`), **`p.His445Asn`** (Uganda `7`), and **`p.His445Asp`** (Uganda `7`).
* **Putative Compensatory Evolution (`10.8%`):** Non-RRDR variants such as **`p.Val534Ala`** (Tanzania, Lineage 3, `n = 7`), **`p.Glu481Ala`** (Tanzania, Lineage 4, `n = 6`), and **`p.Val496Met`** (Uganda, Lineage 3, `n = 6`) co-occurred exclusively with canonical RRDR mutations.
* **Standalone Non-RRDR Probe Blind Spots (`5.4%`, 17 isolates):**
  * **`ERR040132` (Uganda, Lineage 4):** Carried **`p.Val170Phe`** (`POS 760314`, alongside `p.Arg827Cys`) without any RRDR mutation—a WHO-recognized high-confidence rifampicin-resistance mutation located upstream of the RRDR that evades standard probe-based assays.
  * **`ERR3077970` (Tanzania, Lineage 3):** Carried **`p.Leu452Pro`** (`POS 761161`), a borderline resistance mutation at the 3' boundary of the RRDR associated with discordant phenotypic/genotypic susceptibility results.
  * **Lineage-Specific Clusters:** **`p.Asp634Gly`** (`n = 5`, Tanzania Lineage 4) and **`p.Ser61Leu`** (`n = 3`, Tanzania Lineage 4) were identified as standalone variants warranting phenotypic DST correlation.

---

## Visualizations

### Diagnostic Classification & Lineage Distribution
![East Africa rpoB Summary Panels](figures/East_Africa_rpoB_Summary_Panels.png)

### Top 10 Non-Synonymous *rpoB* Mutations by Country
![Top 10 Non-Synonymous rpoB Mutations](figures/East_Africa_rpoB_Top10_Chart.png)

---

## Reproducibility & Usage

1. Clone this repository and install dependencies:
   ```bash
   git clone https://github.com<your-username>/east-africa-mtb-rpob-surveillance.git
   cd east-africa-mtb-rpob-surveillance
   pip install -r requirements.txt
   ```
2. Open `notebooks/East_Africa_rpoB_Analysis.ipynb` in Google Colab or Jupyter Notebook. The notebook automatically queries the Figshare v2 API (`article 21803712`), extracts the East African subset without unpacking the full 13,753-genome VCF archive to permanent storage, and regenerates all summary tables and figures.

---

## Data Source & Citation
Laamarti, M., El Fathi Alaoui, Y., El Fermi, R., Daoud, R., & El Allali, A. (2023). *Afro-TB dataset as a large scale genomic data of Mycobacterium tuberculosis in Africa*. Scientific Data / Figshare. https://doi.org
