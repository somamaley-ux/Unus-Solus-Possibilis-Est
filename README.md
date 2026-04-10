# Unus Solus Possibilis Est

Standalone Lean 4 package for the formalization of the paper "Unus Solus Possibilis Est".

## Entry Points

- `Main.lean`: imports the standalone `MaleyLean` package surface
- `MaleyLean/UnusSolusPossibilisEstPaperSurfaceSummary.lean`: canonical top-level paper theorem surface
- `Checks/Axiom/UnusSolusPossibilisEstPaperSurfaceSummaryAxiomCheck.lean`: dedicated no-axiom audit
- `Checks/Axiom/UnusSolusPossibilisEstAxiomCheck.lean`: broader paper audit

## Manuscript Assets

- `papers/unus_solus_possibilis_est/main.tex`
- `papers/unus_solus_possibilis_est/Unus_Solus_Possibilis_Est.pdf`

## Build

```powershell
lake build
lake env lean Checks\Axiom\UnusSolusPossibilisEstPaperSurfaceSummaryAxiomCheck.lean
lake env lean Checks\Axiom\UnusSolusPossibilisEstAxiomCheck.lean
```
