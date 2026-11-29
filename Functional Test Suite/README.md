# Regular-staging functional test fixtures

The execution prompt is `C:\dev\MoFaCTS\docs\functional-test-prompt.md`.
Upload fresh disposable copies as the dedicated ordinary student. Verify Practice,
My Learning and downloaded history before deleting copies. Do not change canonical
source identity or AI settings. This index is a suite reference, not a storage validator.

All ZIPs are directly in `C:\dev\mofacts_config`.

| Context | ZIP | SHA-256 |
| --- | --- | --- |
| Full SPARC | SPARC_Confidence_Interval_student.zip | 89127595ece731f0717a153a9aca20b3164b26d511bbdb47ddc74da988824604 |
| SPARC AutoTutor | Functional_Test_AutoTutor_Confidence_Interval_v1.zip | 6149f667e9c6fd9ce1f4f7f8ec70c45c619beb030f5f278fdd2f085b768a86aa |
| Practice assessment retention | Functional_Test_Practice_Assessment_Retention_v1.zip | 110571e59782617bffb3ab90aaf952d444859d261b93fe71efef7835bdc58c0a |
| Early video | Functional_Test_Early_Video_v1.zip | f4f19bc89dd1b0a9c75b8f517b9a080444a4e3f3dbfbbaa9870f5460ac8540ae |

The SPARC student ZIP matches its selected current TDF/stimulus bytes. The AutoTutor
test ZIP packages current source bytes separately because the older archive differs;
the original archive is preserved. Both keep their configured AI model/provider inputs.

The mixed and video fixtures have README answer keys, source JSON under payload/,
and complete generated English reviews under review/. Their package checks passed
with zero errors/warnings. Archive contents match their reviewed payload hashes.
The video includes the existing original project-generated 20-second test clip and
ordinary questions at 5/10 seconds, not worksheet checkpoints.

These are prepared artifacts, not live functional passes. Browser upload, learner
responses, media rendering, provider calls, progress, exports and deletion remain
to be exercised on regular staging. The 20-upload account allowance is implemented
locally but is not active until the required release gates and staging deployment.