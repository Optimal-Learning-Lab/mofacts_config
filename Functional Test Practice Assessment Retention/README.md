# Functional Test - Practice Assessment Retention

Synthetic functional-test content; original arithmetic prompts. Sources live in payload/. New uploads omit tdfId and experimentTarget. Use supported import-as-copy when needed for a fresh run.

Sequence: instructions -> adaptive learning (maximum four counted trials) -> two scheduled drill trials with feedback -> two test trials without feedback -> persisted 60-second lockout -> two post-interval drill trials with feedback -> completion instructions. Adaptive ordering is not fixed. The formula is copied unchanged from the selected SPARC Confidence Interval student TDF.

Answer key: 2 + 2 = 4; 3 + 3 = 6; 4 + 4 = 8. Select a displayed incorrect answer button for the wrong-answer trial. In each answer-bearing context answer the first question incorrectly and the next correctly, and account for every additional trial. Correct and incorrect feedback last 10 seconds for screenshots; response timeout is 60 seconds. No-feedback assessment must suppress feedback and retain correct scoring in exported history.

The lockout is deliverySettings.lockoutminutes=1 on a real instructions unit, not a display timer. Confirm persistence by reopening before expiry and then answer both post-interval questions.

This fixture supplies no learner data or credentials. Runtime upload, adaptive behavior, lockout, progress and export acceptance remain pending.
