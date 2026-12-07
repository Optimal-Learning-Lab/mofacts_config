# Release acceptance fixtures

Three synthetic lessons for the agent-operated release browser check. Import
as private copies under the explicitly authorized ordinary test student.
Historical lesson names contain "Staging2"; that is content naming, not a host
selection. The release operation and private account binding select production.

- Baseline: type the named color, red or blue. Save, reload, resume and verify
  the newly observed correct response in the real personal-history download.
- Saved math: ten authored equations in a saved SPARC tutor message, including
  `(g\odot h)_i=g_i h_i`. Uses the same instructional Markdown/KaTeX renderer as
  saved AI output. This is a deterministic rendering fixture, not a claim of
  live model-generation coverage. Do not submit an AutoTutor answer in this check.
- Video: the package includes `acceptance-video.mp4`, the project-generated
  20-second synthetic test clip already owned by `Functional Test Early Video`.
  Observe actual playback advancement and decoded frames. It contains colored
  test cards and no external footage or learner data. External YouTube behavior
  is a separate targeted integration check only when that provider path changes.

Baseline/video structure: operator's existing `staging2-baseline-synthetic.zip`
and `staging2-csp-video-synthetic.zip`. The local video is a byte-for-byte copy
of `Functional Test Early Video/payload/functional-test-video.mp4`, SHA-256
`0b28a04a1cf8a15ffdeab0f38e3442eb0bbae3df90a3aa4c3e458d7012bb8693`.
Math structure: existing
`Functional_Test_AutoTutor_Confidence_Interval_v1.zip`, with only the opening
prompt and a synthetic tutor message prepared for this acceptance check.
Questions, cluster identity and response contracts are retained. IDs are omitted
from these reusable sources; the application owns upload validation and copy IDs.

No provider key or AI model call is needed for the acceptance fixture.
Build the ZIP with MoFaCTS `deploy/functional-tests/build-production-fixtures.mjs`;
keep the private server IDs, credentials, screenshots and downloads outside Git.

The upload package is stored at the repository root as
`Release_Acceptance_Fixtures_v1.zip`; editable sources remain in this folder.
