# RNA-seq Differential Expression Analysis

**Deliverables:**
- Volcano Plot
- Heatmap
- Pathway Interpretation
- Differential Expression Summary
- Biological Interpretation Report

---

## 1. Project Overview

**Objective:**  
To identify and interpret differentially expressed genes (DEGs) between two experimental conditions using a public transcriptomic dataset. This study demonstrates the end-to-end pipeline of RNA-seq data analysis.

---

## 2. Differential Expression Summary

- **Total Genes Analyzed:** 437
- **Max Upregulation (log₂FC):** 7.71
- **Max Downregulation (log₂FC):** -6.48
- **Lowest p-value:** 6.1 × 10⁻⁸

---

## 3. Visualizations

### Volcano Plot
![Volcano Plot](figures/volcano_plot.png)

### Heatmap (Top 20 DEGs)
![Heatmap](figures/heatmap_top20.png)

---

## 4. Pathway Interpretation

- **Signaling Pathways:** Significant enrichment in pathways related to cellular response to stimuli.
- **Regulation:** Downregulated genes associated with metabolic repression, upregulated genes with transcriptional activation.
- **Conclusion:** Coordinated response to the experimental stimulus.

---

## 5. Biological Interpretation Report

The experimental treatment induces a **robust transcriptional response**. 

- **Upregulated Genes:** Support adaptive response and survival mechanisms.
- **Downregulated Genes:** Suppress non-essential processes to redirect resources.

**Clinical Relevance:** Top DEGs are good candidates for qRT-PCR validation and functional studies.