# Rules of Machine Learning (SPARC)

Adapted from Martin Zinkevich, [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml), Google for Developers, last updated August 25, 2025. The source page identifies its text license as [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). The tutor targets are rephrased and the library cases and probes were written for this lesson.

## Instructional design

The lesson assumes prior exposure to supervised learning, held-out evaluation, and basic probabilities. The source glossary supports those prerequisites. The appendix’s Google-specific product histories serve as examples. They are outside the learning targets.

The sequence follows the guide’s progression from a first baseline to a mature service. Each tutoring unit opens with a specified target. MoFaCTS computes the rest of the target path during upload from the unit’s expectations. The tutor selects instruction and questions and can revisit a misconception. Completion is based on the categorized agent policy’s eligible-target check, using the authored coverage and misconception thresholds of 0.8 and 0.2.

Three pairs of rules share a target. Rules 1 and 3 form one decision about when to replace a working heuristic. Rules 12 and 13 together yield a practical first objective. Rules 19 and 21 connect feature specificity to available evidence. The skew unit keeps temporal holdout design separate from diagnosing an observed discrepancy across offline and live environments.

The listed probes and misconceptions are author-generated. The probes illustrate evidence of understanding. The misconceptions are possible learner responses. Instruction and questions are generated during delivery, so the probes do not prescribe a fixed dialogue.

The package leaves model and provider settings to the destination. The authoring tool’s administrator-only delivery warning describes its October 2026 snapshot. In the current MoFaCTS source, categorized delivery uses server-verified lesson access for authorized learners. Upload-time graph generation, provider access, learner rendering and accessibility, dialogue and scoring, and adaptive progression still need a learner preview.

## Starting an ML project

A campus library wants to rank search results for newly digitized materials. It has a simple search system and little labeled data.

### Baseline

If a simple heuristic can meet initial needs and representative training data are scarce, launch with the heuristic. With useful data and a defined goal, consider a learned model before expanding into a hard-to-maintain stack of rules.

[Rule 1](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_1_don’t_be_afraid_to_launch_a_product_without_machine_learning) [Rule 3](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_3_choose_machine_learning_over_a_complex_heuristic)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A library with little search feedback ranks exact title matches first. Months later it has useful judgments and dozens of special-case rules. What would you do at each stage, and why?

**Possible misconception** A ranking product needs a trained model before it can be launched.

### Instrumentation

Instrument the existing system before choosing a training objective so you have historical baselines and can compare several outcomes after a change.

[Rule 2](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_2_first_design_and_implement_metrics)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** Before training a search model, when would you start tracking successful finds, query reformulation, and empty results?

**Possible misconception** Logging only the eventual training objective gives enough evidence to judge a launch.

### First pipeline

Start with a simple model and features so you can establish and check the full path from labeled examples to live predictions and use the result as a baseline.

[Rule 4](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_4_keep_the_first_model_simple_and_get_the_infrastructure_right)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** The team can build a small linear ranker now or spend a quarter on a complex ranker while the deployment path stays untested. What should it establish first, and what does that choice buy the team?

**Possible misconception** A more sophisticated first model makes it easier to tell whether a poor result came from the model or the pipeline.

### Fixed fixture

Test example construction and model serving independently of training. A fixed model given equivalent inputs should return the same score in both environments.

[Rule 5](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_5_test_the_infrastructure_independently_from_the_machine_learning)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** The pipeline can retrain successfully, but scores from its exported model look wrong. What two checks could isolate an infrastructure problem without retraining?

**Possible misconception** A successful training run verifies that inference reads the same inputs and loads the exported model correctly.

### Selection audit

Before reusing a pipeline, check which records it excludes and whether those exclusions fit the new task or remove examples needed for it.

[Rule 6](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_6_be_careful_about_dropped_data_when_copying_pipelines)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A pipeline built for recent-news search discards documents older than seven days. What should you examine before using it to train a historical archive ranker?

**Possible misconception** If a reused pipeline runs successfully, its original record exclusions are safe for the new task.

### Heuristic signal

Reuse useful information from an existing heuristic as a score, its underlying inputs, or a justified label adjustment. Keep a genuine eligibility constraint outside the learned ranker.

[Rule 7](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_7_turn_heuristics_into_features_or_handle_them_externally)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A reading-list ranker uses a hand-built topic score and also forbids showing embargoed items. How could a learned ranker use each part of the existing system?

**Possible misconception** A learned ranker must relearn embargo status from engagement examples to keep those documents out of results.

## Operating the first pipeline

A library team has a working search ranker and is deciding when to replace the current version and which user behavior to predict.

### Freshness

Set retraining and monitoring priorities according to how quickly performance declines as the model ages.

[Rule 8](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_8_know_the_freshness_requirements_of_your_system)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A room search model responds to schedules that change daily while a document subject model stays useful for months. How would you decide whether both need nightly updates?

**Possible misconception** All models in the same product should use the same refresh schedule regardless of measured degradation.

### Export gates

Check an export candidate against held-out data and sanity criteria before making it available to users. Hold the export when those checks fail or the data are suspect.

[Rule 9](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_9_detect_problems_before_exporting_models)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A nightly candidate has far weaker held-out performance and includes a feed with missing labels. What should happen to that candidate?

**Possible misconception** A nightly candidate that finishes training should go live before anyone investigates questionable data.

### Silent failures

Monitor data freshness and feature coverage because a stale feed or missing feature can gradually degrade predictions while the service keeps returning results.

[Rule 10](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_10_watch_for_silent_failures)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** Search responds as usual, but the availability feature fell from 94% populated to 61%. Which evidence would distinguish a data problem from a web outage?

**Possible misconception** A service that still returns predictions cannot have a serious feature pipeline failure.

### Feature ownership

Give each production feature an accountable owner and document its meaning, origin, and intended use so changes and incidents can be diagnosed.

[Rule 11](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_11_give_feature_columns_owners_and_documentation)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A field called recent_interest spikes after a migration. What documentation and ownership would help the on-call engineer trace the change?

**Possible misconception** A descriptive field name supplies enough information to debug a feature months after it was introduced.

### First objective

Start with a measurable outcome attributable to an action by the system as a training proxy. Track broader user and product outcomes when judging a release.

[Rule 12](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_12_don’t_overthink_which_objective_you_choose_to_directly_optimize) [Rule 13](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_13_choose_a_simple_observable_and_attributable_metric_for_your_first_objective)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** You can observe whether a search result was saved and whether a visitor returns a week later. Which signal would you try for the initial ranking objective, and how could you use the other?

**Possible misconception** Any improvement in the event optimized during training proves that the overall product improved.

### Interpretable baseline

Use an interpretable probabilistic baseline when feasible so differences between predicted and observed event rates can help reveal problems.

[Rule 14](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_14_starting_with_an_interpretable_model_makes_debugging_easier)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A logistic model predicts a 40% save rate for one cohort, but 4% of that cohort saves a document. What does the interpretable prediction let the team investigate?

**Possible misconception** Developers can interpret an arbitrary ranking score as an event probability without checking how the model produces it.

### Policy and ranking

Use a policy layer to apply filtering decisions separately from quality ranking so engagement with unsuitable content cannot drive ordinary ranking decisions.

[Rule 15](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_15_separate_spam_filtering_and_quality_ranking_in_a_policy_layer)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** An open submission catalog has duplicate and prohibited listings with unusually high engagement. Which decisions belong to filtering and which to quality ranking?

**Possible misconception** High engagement is sufficient for unsuitable content to pass a policy screen if the ranking score is high.

## Choosing and maintaining features

A library consortium has deployed its first ranker. It is adding signals from several catalogs and has uneven training data across queries.

### Iteration

Plan for repeated releases and preserve the ability to change features and compare versions cheaply.

[Rule 16](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_16_plan_to_launch_and_iterate)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A team is deciding whether to postpone the first usable release until it has tried every proposed feature. How would you plan the release sequence?

**Possible misconception** Every promising feature must be in the first release because retraining after launch is a sign of an incomplete pipeline.

### Observed signals

Establish a baseline with directly observed signals before depending on learned features that can change or reflect an upstream model's different objective.

[Rule 17](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_17_start_with_directly_observed_and_reported_features_as_opposed_to_learned_features)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A catalog has measured borrowing counts and an embedding trained to predict forum replies. Which would you try for a first baseline, and what extra uncertainty does the embedding introduce?

**Possible misconception** A learned upstream feature automatically reflects the downstream team's objective.

### Cross context signals

Use useful item-level evidence from another context to help score items that have little history in the current one.

[Rule 18](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_18_explore_with_features_of_content_that_generalize_across_contexts)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** New titles in the regional catalog have meaningful circulation in branch catalogs but no regional search clicks. What item-level feature could help and why?

**Possible misconception** A title with no interactions in the current interface can only be scored using interactions from that interface.

### Feature granularity

Match feature granularity to the amount of supporting data. Specific indicators can help well-observed cases, while sparse cases need features that share evidence across examples.

[Rule 19](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_19_use_very_specific_features_when_you_can) [Rule 21](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_21_the_number_of_feature_weights_you_can_learn_in_a_linear_model_is_roughly_proportional_to_the_amount_of_data_you_have)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** You have many judgments for a few common queries and almost none for rare queries. Where could exact query-item indicators help, and why would shared signals matter for the tail?

**Possible misconception** Each extra exact query-item indicator is equally reliable regardless of how much data support it.

### Transformations

Use bins to represent different effects across numerical ranges and crosses to represent joint conditions. Check support for the combinations you introduce.

[Rule 20](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_20_combine_and_modify_existing_features_to_create_new_features_in_human­-understandable_ways)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A one-hour wait is acceptable for digital files but rare for in-person pickup. How could you encode a wait range whose meaning depends on delivery mode?

**Possible misconception** Crossing many categories guarantees better generalization because each resulting indicator is more specific.

### Feature retirement

Retire unused features after checking their contribution and which cases they cover. A feature with narrow coverage may still help its slice substantially.

[Rule 22](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_22_clean_up_features_you_are_no_longer_using)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A useful signal is populated for only 2% of requests, and another costs time to maintain but has no measurable contribution. What evidence would you use before removing either?

**Possible misconception** Population-wide coverage below 5% is by itself sufficient reason to remove a feature.

## Evaluating ranking changes

A regional library is comparing a candidate ranker with the current version before widening a trial. The team wants to improve useful search results, including access to newly added materials.

### Representative users

Use intended users or credible proxies to evaluate changes because the development team's behavior may differ from the audience's behavior.

[Rule 23](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_23_you_are_not_a_typical_end_user)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** The developers find their preferred documents quickly, but users unfamiliar with catalog terminology make up most traffic. Who else should assess the candidate?

**Possible misconception** Developer use is enough evidence of typical learner or customer experience when the developers know the product well.

### Change in results

Compare the actual decisions of a candidate and baseline, accounting for where changed results appear. Verify that the comparison is stable before interpreting small differences.

[Rule 24](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_24_measure_the_delta_between_models)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** Two search models have similar summary scores. One often changes the top result while the other only swaps items near the bottom. What would you measure to reveal the difference?

**Possible misconception** Matching aggregate scores imply that two models present essentially the same rankings to users.

### Decision quality

Compare the quality of the decisions taken using model predictions. A better prediction score can accompany a worse ranking or filtering outcome.

[Rule 25](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_25_when_choosing_models_utilitarian_performance_trumps_predictive_power)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A classifier's offline predictions improve, but at the deployed cutoff more wanted requests are sent for manual review. Which outcome would you inspect to make the operational decision?

**Possible misconception** An improvement on the prediction metric settles the launch decision even when the deployed policy handles requests worse.

### Error patterns

Inspect recurring errors under the current evaluation criterion and look for signals the model can use. If the unwanted behavior is rewarded by that criterion, the goal also needs attention.

[Rule 26](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_26_look_for_patterns_in_the_measured_errors_and_create_new_features)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** Technical manuals rank too low on task-based relevance judgments. The model has no signal for document type. What would you try, and how would the investigation change if your metric already rewarded the wrong results?

**Possible misconception** Adding a feature for unwanted behavior will fix it even when the training objective rewards that behavior.

### Quantify problems

Turn an observed failure into a reproducible measure before trying to optimize it.

[Rule 27](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_27_try_to_quantify_observed_undesirable_behavior)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** People complain that popular novels crowd out assigned readings on course-code searches. How would you measure whether that happens and whether it improves?

**Possible misconception** A few examples of an annoying result are enough to tell how prevalent the problem is.

### Long run exposure

Check whether a candidate can continue to expose new items and learn from their outcomes even when short-run results match the incumbent.

[Rule 28](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_28_be_aware_that_identical_short-term_behavior_does_not_imply_identical_long-term_behavior)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** An incumbent finds similar titles using document attributes. A candidate matches this week's results using each title's historical clicks. How could the candidate behave differently when new titles arrive?

**Possible misconception** Matching short-term experiment metrics proves that two rankers will collect equivalent training evidence over time.

## Diagnosing training-serving skew

A search team is investigating why a model that looked sound in development behaves differently when it serves current users.

### Served feature logging

Log the feature values actually used for a sample of served predictions so you can compare them with training features or use appropriate logged values for training.

[Rule 29](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_29_the_best_way_to_make_sure_that_you_train_like_you_serve_is_to_save_the_set_of_features_used_at_serving_time_and_then_pipe_those_features_to_a_log_to_use_them_at_training_time)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A training pipeline reconstructs feature values days after search requests. What evidence would let you check whether it reconstructs the values the model really saw?

**Possible misconception** Logging only the model score is sufficient to identify which feature differs between training and serving.

### Weighted sampling

When examples from the target population have known positive inclusion probabilities, use weight 1 divided by inclusion probability to correct unequal sampling. An event always kept has weight one, and an event retained with probability one quarter has weight four.

[Rule 30](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_30_importance-weight_sampled_data_don’t_arbitrarily_drop_it)

**Category** `fact-model-rule`. Retrieve the inverse-probability relation, explain what it corrects, and apply it to a sampling plan.

**Example probe** All rare events are kept, but ordinary events are independently retained with probability 0.25. What weights correspond to the two groups, and what difference are you correcting?

**Possible misconception** When ordinary events are sampled at one quarter of their original frequency, giving them weight 0.25 restores their contribution.

### Mutable joins

A mutable join can assign different values to the same event in training and serving. Capture serving-time values or reconstruct them with time-appropriate records.

[Rule 31](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_31_beware_that_if_you_join_data_from_a_table_at_training_and_serving_time_the_data_in_the_table_may_change)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** An evening training job joins a morning search to today's latest stock count, which has since changed. What went wrong and what evidence would preserve the morning view?

**Possible misconception** A join on the same document identifier always produces the same feature values at training and serving.

### Shared transforms

Reuse feature transformation code across training and serving where possible so the same input is represented consistently.

[Rule 32](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_32_re-use_code_between_your_training_pipeline_and_your_serving_pipeline_whenever_possible)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** Training lowercases a query before tokenization, while serving drops punctuation first and preserves capitals. What change would reduce divergence between the two implementations?

**Possible misconception** Separate feature implementations stay consistent automatically as long as they expose identical column names.

### Temporal holdout

Evaluate a model on events later than the training period to approximate predicting future production requests.

[Rule 33](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_33_if_you_produce_a_model_based_on_the_data_until_january_5th_test_the_model_on_the_data_from_january_6th_and_after)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** A catalog changes each term. You can hold out a random 20% of records across the same months or reserve the following month. Which check better approximates deployment after training, and why?

**Possible misconception** A random split within the training period establishes how well the model handles a later term with changed traffic.

### Selective observation

A filter makes routine labels selective when blocked items are never observed. Collect independent labels on a small representative sample spanning the filter decision when feasible.

[Rule 34](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_34_in_binary_classification_for_filtering_such_as_spam_detection_or_determining_interesting_emails_make_small_short-term_sacrifices_in_performance_for_very_clean_data)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A book-return routing system gets human corrections only for requests it sends to the help desk. How could the team find mistakes among requests routed away without relying on help-desk records alone?

**Possible misconception** User feedback on requests allowed through a filter represents requests on both sides of the cutoff.

### Policy induced skew

Changing a ranker changes which results receive exposure and outcome data. Treat historical popularity as evidence from the earlier policy and preserve access to relevant alternatives.

[Rule 35](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_35_beware_of_the_inherent_skew_in_ranking_problems)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A ranker trained on the former policy starts putting globally popular items first even for niche queries. Why can training on those new logs reinforce the pattern?

**Possible misconception** A logged item's absence of clicks shows a lack of interest even if the old ranker rarely displayed it.

### Position effects

Displayed position influences clicks. If estimating position effects, keep them separate from item scoring and compare candidates with position held constant or omitted before placement.

[Rule 36](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_36_avoid_feedback_loops_with_positional_features)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A result attracts more clicks when it moves from slot five to slot one. Why should a pre-ranking relevance score treat position separately, and how can candidates be compared?

**Possible misconception** A high click rate at the top of the page demonstrates that position had no influence on the result's observed clicks.

### Skew localization

Compare training with same-period held-out data, then evaluate on later data. Compare the same examples and fixed model across offline and live paths to isolate implementation differences.

[Rule 37](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_37_measure_trainingserving_skew)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** The frozen model performs well on a same-period holdout, worse on next week's events, and gives different scores to identical replayed requests offline and live. Which comparison points to an implementation mismatch?

**Possible misconception** A same-example score mismatch between live and offline execution is primarily evidence that users changed over time.

## Improving a mature system

A library consortium has iterated on a well-instrumented catalog search system. Gains have slowed, and there are tradeoffs between clicks, successful finds, and repeat use.

### Objective alignment

When performance improvements fail to advance the product goal, test whether the objective rewards the desired behavior before investing in more features.

[Rule 38](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_38_don’t_waste_time_on_new_features_if_unaligned_objectives_have_become_the_issue)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** After several releases, more visitors click results but fewer find a usable document. What should the team reconsider before another round of feature engineering?

**Possible misconception** Better features for predicting clicks will necessarily steer the product toward more successful finds.

### Launch tradeoffs

Judge release tradeoffs using several measured outcomes as evidence about long-term goals. Training-objective gains alone cannot resolve conflicting launch outcomes.

[Rule 39](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_39_launch_decisions_are_a_proxy_for_long-term_product_goals)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A search change increases clicks and decreases successful finds and return visits. What evidence should shape the launch decision?

**Possible misconception** A statistically clear improvement in the optimized metric automatically overrides declines in other important product outcomes.

### Ensemble design

When combining compatible base predictions, use a simple combiner over their scores and preserve the intended direction of each score's effect.

[Rule 40](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_40_keep_ensembles_simple)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** Three base models estimate probabilities of the same desirable outcome. What should the combiner receive, and what should happen when one base probability rises while the others stay fixed?

**Possible misconception** When compatible base scores all estimate the same desirable event, a higher score should routinely make the ensemble probability lower.

### New signal

When repeatedly refining existing features yields little and the goal is aligned, test a different source of information and judge its expected benefit against added complexity.

[Rule 41](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_41_when_performance_plateaus_look_for_qualitatively_new_sources_of_information_to_add_rather_than_refining_existing_signals)

**Category** `rule`. Discriminate when the procedure applies and choose the corresponding action.

**Example probe** Six changes to title matching barely moved the metrics. The team can test independent citation relationships or try yet another text-normalization option. Which experiment directly tests for new signal?

**Possible misconception** The first response to any plateau should be more elaborate combinations of the signals the model already uses.

### Distinct ranking goals

Treat relevance, diversity, and personalization as distinct ranking goals that may be weakly reflected by popularity signals. Measure their value directly or through downstream outcomes.

[Rule 42](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_42_don’t_expect_diversity_personalization_or_relevance_to_be_as_correlated_with_popularity_as_you_think_they_are)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** A ranking change raises clicks by showing more of the same popular publisher. What additional evidence would test whether the results improved for specialized queries?

**Possible misconception** A popularity increase establishes that results are also more diverse and more relevant to each query.

### Cross product transfer

Check which relationships and behaviors transfer between products. A useful relationship signal can carry across contexts, while predicted interests may change with the task.

[Rule 43](https://developers.google.com/machine-learning/guides/rules-of-ml#rule_43_your_friends_tend_to_be_the_same_across_different_products_your_interests_tend_not_to_be)

**Category** `model-rule`. Explain the relationship or mechanism and use it to decide what to do in a new case.

**Example probe** Two community services share some users. Contacts overlap, but people use one service for research and the other for hobbies. What would you validate before copying a personalization model?

**Possible misconception** Shared accounts across two products guarantee that a user's predicted content interests transfer unchanged.
