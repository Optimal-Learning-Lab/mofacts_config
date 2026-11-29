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
| Practice assessment retention | Functional_Test_Practice_Assessment_Retention_v1.zip | f717c06ea5ddac374407c124ac19467154522469086970811be0264d9580c71c |
| Early video | Functional_Test_Early_Video_v1.zip | 822c3bc3c625056d7282cefcdc3c555a272142b2da28c2f651cf514d549b182f |

The SPARC student ZIP matches its selected current TDF/stimulus bytes. The AutoTutor
test ZIP packages current source bytes separately because the older archive differs;
the original archive is preserved. Both keep their configured AI model/provider inputs.

The mixed and video fixtures have README answer keys, source JSON under payload/,
and complete generated English reviews under review/. Their package checks passed
with zero errors/warnings. Archive contents match their reviewed payload hashes.
The video includes the existing original project-generated 20-second test clip and
ordinary questions at 5/10 seconds, not worksheet checkpoints.

The mixed/video hashes include the approved answer-button wording corrections.
Record these actual package hashes with each new run. Do not treat fixture
preparation or a prior run as a pass for a later deployed application candidate.
The reusable ordinary student's 20-upload allowance is deployed on regular
staging; verify its remaining allowance through the upload UI for each run.
