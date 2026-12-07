# Evidence index

| ID | Report claim | Repository evidence | Verification/status |
|---|---|---|---|
| E1 | Base versus final LoRA on 553 | evidence/qwen32_epoch2/ | Full audits, summary, manifest; metrics independently recomputed |
| E2 | Earlier stopping | evidence/qwen32_epoch1/ | Full after audit; baseline fingerprint checked against E1 |
| E3 | Commercial comparison and token cost | evidence/openai/ | Full audit/config/summary; IDs, prompt, usage and arithmetic checked |
| E4 | Management charge and submission | course_reference/Management_Briefing.docx; Final_Assignment_Instructions.docx | Supplied course source documents |
| E5 | Human workflow | evidence/demo/observations.md | Reported demo synthesis; final code/screenshots not bundled |
| E6 | Scope, data, splits | evidence/data/scope_and_split.md; course_reference/Data_Dictionary.docx; Data_Briefing.docx | Supplied checks; raw CSV omitted; near-duplicates untested |
| E7 | Training/source and earlier prompt experiments | src/train_qwen32_lora.py; evidence/training/; evidence/history/experiments.json | Recovered source compiles and matches recorded training fingerprint after trailing-newline normalization; other execution artifacts still to collect |
| E8 | Small-model adaptation | evidence/history/experiments.json | Supplied terminal results; full original audit missing |
| E9 | Error examples | evidence/error_review/six_case_review.txt | Reproducibly selected examples; not expert adjudication |
| E10 | Illustrative economics | evidence/economics/Assignment_10_Alternatives.xlsx | Original illustrative workbook; limitations/corrections explained in report |
| E11 | Historical control/failure evidence | evidence/historical_controls/ | Original workshop documents; underlying logs still to collect |

Generated analysis: `analysis/verified_results.json` and `analysis/comparison.csv`. Integrity: `FILE_MANIFEST.json` lists SHA-256 fingerprints of bundled files except itself. These checks verify file identity and internal consistency, not banking correctness or authenticity of predictions.
