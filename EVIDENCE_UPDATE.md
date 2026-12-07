# December 7, 2026 evidence update

68 files from the supplied NYU archive passed SHA-256 collection-manifest checks. The new 553-case audit copies are byte-identical to the previously verified copies. Original Python files pass syntax compilation; no model was loaded or called.

| Highlight | Current status |
|---|---|
| E7 execution evidence | Original training source, training log/config, successful smoke-test source, service generator and final service source recovered. Partial version constraints recovered. Slurm launch files, helper imports and full environment record remain missing. |
| E8 historical adaptation | Original Assignment 6 training script, base-161 and lora-160 logs and adapter config included. Later 0.5B 169/29 before/after audits and configuration included separately. Assignment 6 submission document is still not bundled. |
| E10 economics | Workbook remains the original illustrative source. Obsolete performance narrative and check-cell references still need correction. No financial assumptions were changed in this update. |
| E11 historical controls | Original job-342 log, audit and summary included. Summary confirms 126 live cases, zero valid outputs and 126 manual-review blocks; 10/10 injected checks recorded separately. |

## Locations

Original relative NYU paths are preserved beneath `evidence/original_nyu/`. `COLLECTION_MANIFEST.json` records original file fingerprints. `FILE_MANIFEST.json` covers the updated package. Some prompt files contain course complaint text; this remains an instructional evidence package, with redistribution permission to be confirmed before public publication.

The report bundled here is the December 4 draft. This status update supersedes its collection-status notes only. The additional material does not change the reported final 553-case results or management recommendation.

## Remaining handoff gaps

Final employee app files; original model-evaluation runners; `qwen32_validation.py` and other imported helper modules; exact node-specific Python launch setup and complete dependency record; original Slurm launch commands/scripts; adapter-weight transfer/access instructions; authorized access to the source datasets and base checkpoint. The original constraint file pins only Torch, Transformers and NumPy and is not a complete environment lockfile.

No base-model or adapter weights were included. Tokenizer JSON files are included as original supporting files. No embedded OpenAI-style API keys were detected by the focused scan; this is not a complete security audit.
