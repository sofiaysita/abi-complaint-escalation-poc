# Handoff status

## Complete for score reproduction

- Raw 553-case audits for base Qwen, epoch-1 and epoch-2 adapters, and GPT-5.2.
- Recorded prompts, identifiers, input/model/adapter fingerprints, and settings in manifests/configuration.
- Standard-library analysis verifier; generated comparison and uncertainty intervals.
- Revised management report, evidence index, selected course source documents and historical records.

## Still collect from NYU / Windows before claiming full execution reproducibility

| Item | Original location / action |
|---|---|
| Full final training-run directory | NYU `~/qwen32_lora_training/run_20261202T163443087478Z/`; collect config, 29-case audits/summary, training_selection, logs; adapter kept separately |
| Epoch-1 and final adapter | Same directory `adapter_epoch_1/` and `adapter/`; base model location is recorded in manifests. Use approved private storage or a documented transfer, not ordinary Git for base weights |
| Training helper | `~/qwen32_validation.py`; required instructions import |
| Evaluation runners | `~/evaluate_qwen32_553.py`, `~/evaluate_qwen32_epoch1_553.py`, plus Slurm submission commands/logs |
| Final trained-service script | Recover actual script used for job 454; do not substitute an earlier smoke-test loader |
| Final app | Windows final `app.py`, `model_client.py`, `index.html`; collect from the version used in the successful trained-model demo |
| OpenAI runner | Windows Downloads `evaluate_openai_553.py` and `test_openai_abi.py`; inspect for credentials before committing |
| Exact environment | Capture package versions and node-specific interpreter/PYTHONPATH configuration; original environments differed by node |
| Original early experiment audits | Prompt, few-shot, small-model, validator, and held-out run evidence referenced in the report |
| Team gate ratification | Confirm recommendation, names, responsibilities, and reviewed document version |

Do not commit API keys, authentication tokens, passwords, or the employee SQLite database. Do not run training just to verify this evidence repository. A private repository URL alone does not guarantee the reviewer can run the 32B model without NYU resources.
