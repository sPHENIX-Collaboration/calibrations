# Proposed Herwig jet cards for the official sPHENIX production (J. Nagle, 2026-12-09) -- PROPOSAL, not yet in calibrations

Herwig 7.3.0 default tune, CT14lo, p+p 200 GeV, QCD 2->2 (MEQCD2to2), unweighted, Cuts:MHatMin 2 GeV.
One self-contained card per sample, read in-process by PHHerwig7 (no saverun / run command).
All cards pass `Herwig read` with Herwig 7.3.0.

| Card | JetKtCut:MinKT c [GeV] | Trigger (PHHerwig7JetTrigger): anti-kT R=0.4, particles |eta|<1.5, jet pT > |
|---|---|---|
| Herwig_Jet12.in | 3  | 12 GeV |
| Herwig_Jet15.in | 5  | 15 GeV (optional, not used by PPG08/09/10) |
| Herwig_Jet20.in | 7  | 20 GeV |
| Herwig_Jet30.in | 12 | 30 GeV |
| Herwig_Jet40.in | 20 | 40 GeV |
| Herwig_Jet50.in | 25 | 50 GeV |
| Herwig_Jet60.in | 30 | 60 GeV |

The cut values come from the measured completeness of a MinKT = c sample (complete within 2% from about
max(2c, c + 9 GeV)).  The trigger branch for the production macro is in ../macros/G4_Herwig7_Setup.C
(not yet compiled or run in Fun4All).  Deck: ../nagle_herwig_jet_request.pdf.  Validation runs: ../runs/ (see ../README.md).

## 2026-12-10
All seven cards now set `MPIHandler:IdenticalToUE 0` (the Herwig authors' setting for QCD 2->2 jet samples). Cards without it are in `Backup_20261209_noIdenticalToUE/`.

Added 2026-12-10: `Herwig_Jet5.in`, the low-pT sample (cut 1.478 GeV = MPI pTmin, MHatMin 2.956 GeV, trigger jet above 5 GeV).
