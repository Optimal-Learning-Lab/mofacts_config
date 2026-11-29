# Functional Test - Early Video Questions

A real local MP4 with ordinary video question checkpoints at 5 and 10 seconds. It does not use worksheet checkpoints or a condition root. Playback can be paused/rewound; manual scrubbing is disabled. Wrong answers do not rewind automatically. Both feedback types remain visible for 10 seconds.

Answer key: opening card = 1; second card = 2. Enter 99 for checkpoint 1 (wrong), then 2 for checkpoint 2 (correct). Retain both answer and video-control history. Let the remaining video finish after checkpoint 2.

Media provenance: byte-for-byte copy of ../Video Worksheet Study Draft/mock-lecture.mp4, an existing original project-generated test clip described in that folder's README. About 20 seconds, 640x360, four colored TEST VIDEO ONLY / Mock concept 1-4 cards with quiet boundary tones; contains no external footage or learner data. Reused specifically for synthetic functional testing, not an instructional study. Source SHA-256: 0b28a04a1cf8a15ffdeab0f38e3442eb0bbae3df90a3aa4c3e458d7012bb8693.

Sources live in payload/. New uploads omit tdfId and experimentTarget. Browser playback, checkpoint behavior, saved history and progress acceptance remain pending.
