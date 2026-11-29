# Complete lesson review


## Functional Test - Practice Assessment Retention

Source TDF: Functional\_Test\_Mixed\_TDF.json. Language: not explicitly specified.

## Complete unit sequence

1. **Test instructions** — Instructions
2. **Optimized practice** — Adaptive practice
3. **Scheduled assessment with feedback** — Scheduled practice or assessment
4. **Assessment without feedback** — Scheduled practice or assessment
5. **One-minute retention interval** — Instructions
6. **Post-interval assessment with feedback** — Scheduled practice or assessment
7. **Finished** — Instructions

### Unit 1 — Test instructions

Instructions: &lt;h2&gt;Functional test: practice, assessment and retention&lt;/h2&gt;&lt;p&gt;This synthetic lesson uses three arithmetic facts: 2 + 2 = 4; 3 + 3 = 6; 4 + 4 = 8. Type numbers. The short practice uses adaptive item selection. Some assessments show feedback and some intentionally do not. A one-minute wait precedes the final assessment.&lt;/p&gt;

Learner activity: read the authored instructions. Any authored minimum/maximum instruction time is listed in the detailed settings.

### Unit 2 — Optimized practice

Uses stimulus groups: 1, 2, 3. Group numbers in this review start at 1.
Adaptive practice: item order and repetitions depend on learner state and the authored selection settings. The exact trial sequence is not predetermined.
Configured practice timer: not explicitly selected. Practice duration: 0 seconds. Other advancement limits and overrides are listed in the detailed settings.

### Unit 3 — Scheduled assessment with feedback

Uses stimulus groups: 1, 2. Group numbers in this review start at 1.
The authored schedule determines trial order, input method, and study/practice/test behavior. Trial templates and randomization settings are included below.

Schedule has 2 positions. Cluster assignment follows the authored cluster list; condition order follows the authored template positions.

Template group A:
- Entry 1: drill: ask and give configured feedback, typed response, stimulus variant 1, offset 0 from its template start.
- Entry 2: drill: ask and give configured feedback, typed response, stimulus variant 1, offset 0 from its template start.

### Unit 4 — Assessment without feedback

Uses stimulus groups: 1, 2. Group numbers in this review start at 1.
The authored schedule determines trial order, input method, and study/practice/test behavior. Trial templates and randomization settings are included below.

Schedule has 2 positions. Cluster assignment follows the authored cluster list; condition order follows the authored template positions.

Template group A:
- Entry 1: test: ask without answer feedback, typed response, stimulus variant 1, offset 0 from its template start.
- Entry 2: test: ask without answer feedback, typed response, stimulus variant 1, offset 0 from its template start.

### Unit 5 — One-minute retention interval

Instructions: &lt;h2&gt;One-minute retention interval&lt;/h2&gt;&lt;p&gt;Wait until this saved interval expires before continuing to the final assessment.&lt;/p&gt;

Learner activity: read the authored instructions. Any authored minimum/maximum instruction time is listed in the detailed settings.

### Unit 6 — Post-interval assessment with feedback

Uses stimulus groups: 1, 2. Group numbers in this review start at 1.
The authored schedule determines trial order, input method, and study/practice/test behavior. Trial templates and randomization settings are included below.

Schedule has 2 positions. Cluster assignment follows the authored cluster list; condition order follows the authored template positions.

Template group A:
- Entry 1: drill: ask and give configured feedback, typed response, stimulus variant 1, offset 0 from its template start.
- Entry 2: drill: ask and give configured feedback, typed response, stimulus variant 1, offset 0 from its template start.

### Unit 7 — Finished

Instructions: &lt;h2&gt;Completed&lt;/h2&gt;&lt;p&gt;Return to Practice and My Learning to review progress, then download the history before deleting this disposable lesson.&lt;/p&gt;

Learner activity: read the authored instructions. Any authored minimum/maximum instruction time is listed in the detailed settings.

## Stimulus content

This includes all authored content, including content not selected by a particular unit.

### Stimulus group 1

- **Cluster KC identity.** — Optional cluster-level knowledge component identity. Semantic values enable intentional shared cluster models across lessons in the same course; numeric values remain valid for legacy/local models.: functional-test.arithmetic.two-plus-two
- **Stims**:
  - **Stim**:
    - **Display**:
      - **Question/stimulus text.** — Main question or stimulus text displayed to the learner. HTML is supported for formatting.: What is 2 + 2? Type the number.
    - **Response**:
      - **Expected correct response.** — The exact answer the learner should provide. Used for answer evaluation and feedback.: 4
      - **Incorrect Responses** — Array of common incorrect answers. Optional, but useful for multiple-choice distractors and speech-recognition grammar support.:
        - **Incorrect Response**: 5
        - **Incorrect Response**: 6
        - **Incorrect Response**: 7

### Stimulus group 2

- **Cluster KC identity.** — Optional cluster-level knowledge component identity. Semantic values enable intentional shared cluster models across lessons in the same course; numeric values remain valid for legacy/local models.: functional-test.arithmetic.three-plus-three
- **Stims**:
  - **Stim**:
    - **Display**:
      - **Question/stimulus text.** — Main question or stimulus text displayed to the learner. HTML is supported for formatting.: What is 3 + 3? Type the number.
    - **Response**:
      - **Expected correct response.** — The exact answer the learner should provide. Used for answer evaluation and feedback.: 6
      - **Incorrect Responses** — Array of common incorrect answers. Optional, but useful for multiple-choice distractors and speech-recognition grammar support.:
        - **Incorrect Response**: 5
        - **Incorrect Response**: 7
        - **Incorrect Response**: 8

### Stimulus group 3

- **Cluster KC identity.** — Optional cluster-level knowledge component identity. Semantic values enable intentional shared cluster models across lessons in the same course; numeric values remain valid for legacy/local models.: functional-test.arithmetic.four-plus-four
- **Stims**:
  - **Stim**:
    - **Display**:
      - **Question/stimulus text.** — Main question or stimulus text displayed to the learner. HTML is supported for formatting.: What is 4 + 4? Type the number.
    - **Response**:
      - **Expected correct response.** — The exact answer the learner should provide. Used for answer evaluation and feedback.: 8
      - **Incorrect Responses** — Array of common incorrect answers. Optional, but useful for multiple-choice distractors and speech-recognition grammar support.:
        - **Incorrect Response**: 7
        - **Incorrect Response**: 9
        - **Incorrect Response**: 10

## Detailed unit settings

Delivery settings below show their resolved values; applicability depends on the activity and trial type. Unspecified non-delivery settings are not resolved here and require destination-runtime verification.

### Settings for unit 1 — Test instructions

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Test instructions
- **Instructions shown before the unit.** — HTML or text instructions shown before the unit begins.: &lt;h2&gt;Functional test: practice, assessment and retention&lt;/h2&gt;&lt;p&gt;This synthetic lesson uses three arithmetic facts: 2 + 2 = 4; 3 + 3 = 6; 4 + 4 = 8. Type numbers. The short practice uses adaptive item selection. Some assessments show feedback and some intentionally do not. A one-minute wait precedes the final assessment.&lt;/p&gt;

### Settings for unit 2 — Optimized practice

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | This unit |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | This unit |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Optimized practice
- **Learning Session**:
  - **Cluster range list.** — Space-delimited cluster ranges used by the learning session.: 0-2
  - **Item-selection algorithm.** — Unit engine mode used when selecting the next learning item.: distance
  - **Maximum scored responses.** — Ends the learning session after this many scored responses. A value of 0 leaves the response count unbounded.: 4
  - **Bounded mathematical probability formula.** — JavaScript-like mathematical body validated for the safe formula interpreter. Supports numeric locals, bounded conditionals, approved p inputs, Math primitives, pFunc helpers, diagnostics, and a terminal return p; arbitrary JavaScript, globals, loops, functions, and randomness are rejected.: p.y = -0.77 + .665 \* pFunc.logitdec( p.overallOutcomeHistory.slice( Math.max(p.overallOutcomeHistory.length-60, 0),  p.overallOutcomeHistory.length),  .966)+ .51\* (p.stimSuccessCount) + 11.1 \* pFunc.recency(p.stimSecsSinceLastShown, .443) ; p.probability = 1.0 / (1.0 + Math.exp(-p.y)); return p
- **deliverySettings**:
  - **optimalThreshold**: 0.8
  - **practiceseconds**: 0

### Settings for unit 3 — Scheduled assessment with feedback

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Scheduled assessment with feedback
- **Assessment Session**:
  - **Condition Templates By Group**:
    - **Condition group letters.** — Space-delimited group labels such as "A B C".: A
    - **Cluster repetitions per group.** — Space-delimited counts for how many times clusters repeat per group.: 1
    - **Template repetition counts.** — Space-delimited counts for how many times each group template repeats.: 2
    - **Group trial templates.** — Trial specifications per group. Supports a single string or an array of strings.: 0,f,d,0 0,f,d,0
  - **Initial positions.** — Initial assessment template positions.: A\_1 A\_2
  - **Randomize within groups.** — Randomize order within each assessment condition group.: false
  - **Cluster range list.** — Space-delimited cluster ranges used by the assessment session.: 0-1
  - **Re-randomize cluster assignment.** — Randomize cluster assignment before schedule creation.: false
  - **Permute final schedule ranges.** — Space-delimited final-result ranges to permute independently.: 0-0

### Settings for unit 4 — Assessment without feedback

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Assessment without feedback
- **Assessment Session**:
  - **Condition Templates By Group**:
    - **Condition group letters.** — Space-delimited group labels such as "A B C".: A
    - **Cluster repetitions per group.** — Space-delimited counts for how many times clusters repeat per group.: 1
    - **Template repetition counts.** — Space-delimited counts for how many times each group template repeats.: 2
    - **Group trial templates.** — Trial specifications per group. Supports a single string or an array of strings.: 0,f,t,0 0,f,t,0
  - **Initial positions.** — Initial assessment template positions.: A\_1 A\_2
  - **Randomize within groups.** — Randomize order within each assessment condition group.: false
  - **Cluster range list.** — Space-delimited cluster ranges used by the assessment session.: 0-1
  - **Re-randomize cluster assignment.** — Randomize cluster assignment before schedule creation.: false
  - **Permute final schedule ranges.** — Space-delimited final-result ranges to permute independently.: 0-0

### Settings for unit 5 — One-minute retention interval

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 1 | This unit |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: One-minute retention interval
- **Instructions shown before the unit.** — HTML or text instructions shown before the unit begins.: &lt;h2&gt;One-minute retention interval&lt;/h2&gt;&lt;p&gt;Wait until this saved interval expires before continuing to the final assessment.&lt;/p&gt;
- **deliverySettings**:
  - **lockoutminutes**: 1

### Settings for unit 6 — Post-interval assessment with feedback

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Post-interval assessment with feedback
- **Assessment Session**:
  - **Condition Templates By Group**:
    - **Condition group letters.** — Space-delimited group labels such as "A B C".: A
    - **Cluster repetitions per group.** — Space-delimited counts for how many times clusters repeat per group.: 1
    - **Template repetition counts.** — Space-delimited counts for how many times each group template repeats.: 2
    - **Group trial templates.** — Trial specifications per group. Supports a single string or an array of strings.: 0,f,d,0 0,f,d,0
  - **Initial positions.** — Initial assessment template positions.: A\_1 A\_2
  - **Randomize within groups.** — Randomize order within each assessment condition group.: false
  - **Cluster range list.** — Space-delimited cluster ranges used by the assessment session.: 0-1
  - **Re-randomize cluster assignment.** — Randomize cluster assignment before schedule creation.: false
  - **Permute final schedule ranges.** — Space-delimited final-result ranges to permute independently.: 0-0

### Settings for unit 7 — Finished

#### Effective delivery settings

| Setting | Value | Comes from |
| --- | --- | --- |
| Require correct answer entry before advancing. | false | Runtime default |
| Prevent immediate repeats in adaptive scheduling. | false | Runtime default |
| Target recall probability for adaptive scheduling. | 0.8 | Runtime default |
| Probability of showing study before first drill. | 0 | Runtime default |
| Study-trial duration in milliseconds. | 0 | Lesson setting |
| Answer timeout in milliseconds. | 60000 | Lesson setting |
| Practice timer mode. |  | Runtime default |
| Practice duration in seconds. | 0 | Runtime default |
| Minimum display time in seconds. | 0 | Runtime default |
| Maximum display time in seconds. | 0 | Runtime default |
| Incorrect-review duration in milliseconds. | 10000 | Lesson setting |
| Correct-feedback duration in milliseconds. | 10000 | Lesson setting |
| Allow study trials to be skipped. | true | Lesson setting |
| Lockout length in minutes before the next unit. | 0 | Runtime default |
| Stimulus font size. | 28 | Lesson setting |
| Maximum speech-recognition retry attempts. | 3 | Runtime default |
| Delay before question audio in milliseconds. | 0 | Runtime default |
| Prestimulus prompt duration in milliseconds. | 0 | Runtime default |
| Force-correction prompt |  | Runtime default |
| Force-correction timeout in milliseconds. | 0 | Runtime default |
| Reject near-matches that equal another item’s answer. | false | Runtime default |
| Maximum incorrect attempts allowed for a button trial. | 0 | Runtime default |
| Enable phonetic answer matching. | false | Runtime default |
| Enable branched-answer parsing. | false | Runtime default |
| Reset displayed progress for the unit. | false | Runtime default |
| Allow revisiting the current unit from instructions. | false | Runtime default |
| feedbackType |  | Runtime default |
| Ready-prompt duration in milliseconds. | 0 | Runtime default |
| Display fields for study-only trials. |  | Runtime default |
| Display fields for drill/test trials. |  | Runtime default |
| Prompt placement. | top | Runtime default |
| isVideoSession | false | Runtime default |
| videoUrl |  | Runtime default |
| Correct feedback label | Correct. | Runtime default |
| Incorrect feedback label | Incorrect. | Runtime default |
| Correct feedback color | var(--feedback-correct-color) | Runtime default |
| Incorrect feedback color | var(--feedback-error-color) | Runtime default |
| Show learner answer in feedback | onIncorrect | Runtime default |
| Feedback layout | stacked | Runtime default |
| Show correct answer after incorrect feedback | true | Runtime default |
| Show learner performance stats. | false | Runtime default |
| Show timeout bar. | false | Runtime default |
| Show numeric timeout countdown. | false | Runtime default |
| Number of button columns. | 1 | Runtime default |
| Answer input hint text | Type your answer here... | Runtime default |
| Continue button text. | Continue | Runtime default |
| Skip study button text. | Skip | Runtime default |
| Use case-sensitive answer matching. | false | Runtime default |
| Use accent-sensitive answer matching. | false | Runtime default |
| Show the question number. | false | Runtime default |

Test trials suppress answer feedback regardless of positive feedback durations; drill trials use correct-answer and incorrect-answer durations. These settings do not determine SPARC dialogue completion.

#### Authored unit details

- **Unit name for tracking.** — Tracking/display name for this unit.: Finished
- **Instructions shown before the unit.** — HTML or text instructions shown before the unit begins.: &lt;h2&gt;Completed&lt;/h2&gt;&lt;p&gt;Return to Practice and My Learning to review progress, then download the history before deleting this disposable lesson.&lt;/p&gt;

## Authored lesson settings

- **Full display name for the lesson.** — Full name shown to learners and in reporting.: Functional Test - Practice Assessment Retention
- **Filename of the stimulus JSON file.** — Stimulus/content filename paired with this TDF.: Functional\_Test\_Mixed\_stims.json
- **Show lesson on the learner dashboard.** — When enabled, learners can pick this lesson directly from their dashboard.: false
- **Tags** — Lesson category tags used for organization and filtering.:
  - **Tag**: functional-test
  - **Tag**: synthetic

## Checks and unresolved issues

Schema and implemented package checks passed. This is not a MoFaCTS runtime acceptance test.


## Exact payload inventory

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Functional\_Test\_Mixed\_stims.json | 1325 | 66ab3240b4993ba4c583e3f002396820a694a74b6cf433c6fd3e4522dfa2bd9f |
| Functional\_Test\_Mixed\_TDF.json | 3545 | 13c242c718ec43cdc33fee9e8da48a9e2d45e43bf413c65c24164d82acbdff5d |

Payload fingerprint: `7e16018dd49100a5b24ab4c91ec0504eb3cac639d35839f2c79992988948a5ba`.

Not verified here: learner rendering, media playback, accessibility, model scoring, dialogue quality, adaptive outcomes, or compatibility with a different deployed MoFaCTS version.
