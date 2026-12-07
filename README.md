# ABI Complaint Escalation PoC — Group 3

Employee assistance for **Bank account or service / Deposits and withdrawals** complaints. The model recommends **Escalate / Don't escalate**; a person retains final authority.

## Management recommendation

Pause operational MVP authorization. Completed tests establish technical feasibility and a substantial tradeoff between reference-label agreement, missed escalations, and extra escalations. Neither a low API token cost nor valid output proves useful or safe bank operation.

## Start here

1. Read [Management Briefing](report/Management_Briefing_Draft.docx).
2. Follow [Evidence Index](EVIDENCE_INDEX.md) for claims and source status.
3. Run `python scripts/verify_evidence.py` (Windows: `py scripts/verify_evidence.py`). Requires Python 3.10+ standard library only. **No GPU, network, API key, or paid requests.**
4. Read [comparison.csv](analysis/comparison.csv) and [verified_results.json](analysis/verified_results.json).
5. Read [Handoff Status](HANDOFF_STATUS.md) before attempting model execution.

## Same-case development comparison

| Configuration | Matches / 553 | Missed / 300 | Extra / 253 |
|---|---:|---:|---:|
| Qwen 32B base, reconstructed BF16 | 311 | 9 | 233 |
| Qwen 32B LoRA epoch 1 | 339 | 74 | 140 |
| Qwen 32B LoRA epoch 2 | 352 | 128 | 73 |
| GPT-5.2, reasoning disabled | 301 | 4 | 248 |

All outputs were valid. All four runs used the same complaint instructions. The epoch-1 run reused the verified base audit. Models/tokenizers/serving environments differ. The benchmark was previously used for prompting and later checkpoint selection, so it is **reused development evidence**, not an independent final test. References are instructor-created synthetic labels, not bank ground truth.

The OpenAI run records $0.435743 estimated token cost at the saved rates; infrastructure, review labor, integration, tax, and governance are outside that estimate. Local school access is not zero economic cost.

## What this repository reproduces

Audit-based metrics, paired changes, Wilson intervals, token-cost arithmetic, and evidence-file fingerprints. Analysis is generated from the bundled raw result records; it does not contact any model or regenerate predictions.

## What is not yet a complete handoff

Final app/service/evaluation runners, environment lock, model weights/adapter files, and approved training/evaluation CSVs are not all present. `src/train_qwen32_lora.py` is recovered historical source with NYU-specific dependencies. See HANDOFF_STATUS.md. The report remains a team-review draft.

## Data and sharing

Use a **private repository** for the course submission. Raw source complaint CSVs and model weights are omitted. Raw model outputs and selected error-review excerpts may contain complaint text. Course documents are included for the intended course reviewer; no public redistribution license is granted. Keep keys, local review databases, and personal credentials out of commits.

## Team

Sofia Ysita, Say Kwon, Siming Wu. Final gate ratification and execution owners require team confirmation. AI assisted coding, analysis, and writing; verification and limitations are described in the report.

## December 7 update

68 original NYU files added with verified collection fingerprints. Read `EVIDENCE_UPDATE.md` for corrected collection status and remaining gaps. The management report remains the December 4 draft.
