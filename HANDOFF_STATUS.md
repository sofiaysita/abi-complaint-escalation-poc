# Handoff status

## Available and verified

- All four final 553-case configurations retain complete audited results and offline score reproduction.
- Original NYU training, prompt and few-shot records, 0.5B experiment records, final training log and configuration, and job-342 historical evidence are now bundled under `evidence/original_nyu/`.
- Original final training source matches the recorded training-script SHA-256 exactly.
- Final service source and its creation script are now included. This establishes source availability, not fresh execution verification.
- Partial node constraints are included, but are not a full environment lockfile.

## Remaining

See `EVIDENCE_UPDATE.md`: final app; imported helpers; original evaluation runners; launch scripts; full node-specific environment; adapter access; authorized datasets/base model; economics workbook corrections; team recommendation ratification.

Do not commit credentials or employee SQLite records. The package reproduces scores offline but does not yet provide a complete fresh-machine training/serving handoff.
