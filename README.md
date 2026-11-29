# mSTAT modeling dataset (`model_data.csv`)

Merged participant-level dataset for the machine-learning final project: predicting combat medics' surgical performance (Adjusted IPS) from the language and affect in their think-aloud transcripts.

## Provenance
- **Language features:** LIWC-22 output, one row per participant, run on the whole think-aloud transcript (`Segment` = 1).
- **Outcomes and condition:** the per-participant Adjusted IPS table from the mSTAT study summary sheet.
- **Join key:** participant ID (LIWC `Filename` `M_007.docx` maps to `ID` `M_007`).

## Rows
- **N = 53.** Five participants excluded by the original study (coded with a "Z" prefix for withdrawal, early deployment, or missing recording) were dropped. One further participant (M_078) was removed for a near-empty transcript whose LIWC values were unreliable.
- Training condition counts: Didactic only = 20, mSTAT only = 17, Didactic+mSTAT = 16.

## Column groups

### Identifiers
- `Filename` — source LIWC transcript file (e.g., `M_007.docx`).
- `Segment` — LIWC segment index; always 1 (whole transcript).
- `ID` — participant identifier (e.g., `M_007`); de-identified code.

### Training condition
- `Group` — between-subjects condition: `D only`, `mSTAT only`, or `D+M`.

### LIWC-22 language features (34)
Summary dimensions (standardized 0 to 100 scores): `Analytic`, `Authentic`, `Tone`.

All remaining LIWC columns are the percentage of total words in that category:
`Drives`, `affiliation`, `achieve`, `power`, `cause`, `discrep`, `tentat`, `certitude`, `memory`, `Affect`, `tone_pos`, `tone_neg`, `emotion`, `emo_pos`, `emo_neg`, `emo_anx`, `emo_anger`, `emo_sad`, `swear`, `Social`, `conflict`, `moral`, `need`, `want`, `acquire`, `lack`, `fatigue`, `risk`, `focuspast`, `nonflu`, `filler`.

Feature families used in the ablation:
- **Affect:** `Affect`, `Tone`, `tone_pos`, `tone_neg`, `emotion`, `emo_pos`, `emo_neg`, `emo_anx`, `emo_anger`, `emo_sad`.
- **Drives / motivation:** `Drives`, `affiliation`, `achieve`, `power`, `need`, `want`, `acquire`.
- **Cognition / stance:** `Analytic`, `cause`, `discrep`, `tentat`, `certitude`, `memory`.
- **Other / disfluency:** `Authentic`, `Social`, `swear`, `conflict`, `moral`, `lack`, `fatigue`, `risk`, `focuspast`, `nonflu`, `filler`.

### Outcomes (Adjusted IPS, 0 to 1)
Adjusted IPS is the Individual Performance Score with the critical-error point deduction removed.
- `IPS_Adj_AAE` — axillary artery repair.
- `IPS_Adj_FAE` — femoral artery repair.
- `IPS_Adj_UEF` — upper extremity fasciotomy.
- `IPS_Adj_LEF` — lower extremity fasciotomy.
- `Adj_TRI` — overall Adjusted IPS across procedures; **the modeling target.**

## Notes
- LIWC is whole-session, so the features are person-level (constant across a participant's four procedures). The matched target is therefore the overall score `Adj_TRI` rather than a per-procedure outcome.
