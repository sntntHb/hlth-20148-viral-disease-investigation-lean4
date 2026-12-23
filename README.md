# HLTH-20148: Lean 4 Elementary Ordered-Field Quantitative Model Inspired by HLTH-20148: Grand Challenge in Viral Disease Investigation and Genomic Outbreak Surveillance

[![Verify Lean 4](https://github.com/sntntHb/hlth-20148-viral-disease-investigation-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20148-viral-disease-investigation-lean4/actions/workflows/verify-lean4.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25515607.svg)](https://doi.org/10.5281/zenodo.25515607)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) theoretical model formalization inspired by **HLTH-20148** (Javier Buesa, *"Grand Challenge in Viral Disease Investigation: An Endless Endeavor"*, *Frontiers in Virology*, 2021, `doi:10.3389/fviro.2021.692105`).

## Verification
```bash
lean -o ViralDiseaseInvestigationResolution.olean ViralDiseaseInvestigationResolution.lean
python3 verify_all.py
```

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25515607`](https://doi.org/10.5281/zenodo.25515607)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25515606`](https://doi.org/10.5281/zenodo.25515606)

## Scope & Limitations (Archived)

This archived repository provides an elementary ordered-field quantitative formalization (partially template-based) inspired by the cited literature. The machine-checked proofs establish elementary algebraic and order-theoretic properties of the formal model and **do not resolve the underlying empirical, clinical, or public-health policy open problems** discussed in the referenced work.
