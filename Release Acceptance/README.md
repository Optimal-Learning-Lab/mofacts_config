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
- Video: the existing CSP fixture embeds the external YouTube example
  https://www.youtube.com/watch?v=TitrRpMUt0I. Observe actual playback advancement
  and decoded frames. The package references that video; it does not distribute
  a video file. No real learner data is included.

Baseline/video source: operator's existing `staging2-baseline-synthetic.zip` and
`staging2-csp-video-synthetic.zip`. Math structure: existing
`Functional_Test_AutoTutor_Confidence_Interval_v1.zip`, with only the opening
prompt and a synthetic tutor message prepared for this acceptance check.
Questions, cluster identity and response contracts are retained. IDs are omitted
from these reusable sources; the application owns upload validation and copy IDs.

No provider key or AI model call is needed for the acceptance fixture.
Build the ZIP with MoFaCTS `deploy/functional-tests/build-production-fixtures.mjs`;
keep the private server IDs, credentials, screenshots and downloads outside Git.

The upload package is stored at the repository root as
`Release_Acceptance_Fixtures_v1.zip`; editable sources remain in this folder.
