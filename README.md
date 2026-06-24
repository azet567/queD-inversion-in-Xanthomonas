# queD-inversion-in-Xanthomonas
Lineage-specific genomic inversion expands the queD locus in Xanthomonas arboricola pv. guizotiae, a candidate regulatory adaptation for host specialization.
# queD Inversion in Xanthomonas arboricola pv. guizotiae

This repository contains the data and code for the study:

**A Lineage‑Specific Genomic Inversion Expands the queD Locus in the Host‑Specialized Pathogen Xanthomonas arboricola pv. guizotiae**

---

## 📁 Repository Structure

---

## 📊 Data Availability

All genomic data analyzed in this study are publicly available from NCBI GenBank/RefSeq.

| Strain | Accession | Strategy |
|--------|-----------|----------|
| *X. arboricola* pv. *guizotiae* 7408 | [Accession] | Specialist |
| *X. arboricola* pv. *guizotiae* 7409 | [Accession] | Specialist |
| *X. campestris* pv. *campestris* 8004 | [Accession] | Generalist |
| *X. sontii* PPL1 | [Accession] | Non-pathogenic |

[Full list in supplementary Table S1]

---

## 🧬 Methods Summary

### Analyses Performed

1. **Ortholog identification** — BLASTp, reciprocal BLAST
2. **Phylogenetic reconstruction** — IQ-TREE2, ModelFinder
3. **Selection analysis** — aBSREL, MEME (HyPhy)
4. **Synteny analysis** — clinker, Biopython
5. **Structural modeling** — AlphaFold3, AutoDock Vina

### Software Requirements

- R (v4.0+)
- Python (v3.8+)
- IQ-TREE2
- HyPhy v2.5
- MAFFT v7
- PyMOL v2.5

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/[username]/xanthomonas-queD-inversion.git
cd xanthomonas-queD-inversion
