# A nonclinical test of responsive music

[Home](../README.md) · [Prior work](prior-work.md) · [Listener choices](listener-control.md) · [Sensors](sensors.md) · [Evidence register](evidence-register.md)

**Question.** Among adults who want to feel calmer, does the same piece produce a greater increase in self-reported calm when tempo follows their current pulse than when it follows a realistic, prerecorded tempo pattern?

This is an exploratory design for discussion. No recruitment, study data collection, permissions or ethics approval are in place. The [solo prototype](listening-guide.md) uses a different mapping, an optional 0–10 scale and a fixed original-first order. It cannot run this study. All numbers below are illustrative design choices, not tested settings or clinical thresholds.

## Before any human work

- Obtain an independent research ethics determination and all applicable approvals, privacy and accessibility review, and informed consent **before** any recruitment, calibration or testing. Explain both conditions, masked order, potential discomfort, what is sensed, alternatives and deletion limits. Device permissions are separate from research consent.
- Confirm accessible controls and agree on sound exclusions, a comfortable upper level and a stop method. No imposed stressor, trauma recall, forced breathing or alteration of care. Declining a sensor or skipping any rating is allowed. Plain playback and leaving remain options.
- Consider hearing discomfort, unpleasant memories, overstimulation, fatigue, irritation from sensors, unease about a heartbeat and frustration with feedback. The [NCCIH safety discussion](https://www.nccih.nih.gov/health/providers/digest/music-and-health-science) covers sound level and distressing associations. Pause, mute, disable sensing or end immediately on request, without penalty or explanation. Stop for distress or a failed control. Offer quiet and appropriate support. Do not restart automatically.
- Specify in advance who reviews incidents, how to obtain help and when to suspend the study. An unexpected serious event or a failure of the stop control would suspend further sessions pending review. Count discomfort, withdrawals and failures by condition, including when ratings are missing.
- Agree on the analysis and register it in advance. Relevant design references include [human research ethics principles](https://www.wma.net/policies-post/wma-declaration-of-helsinki/), [neurofeedback reporting guidance](https://pubmed.ncbi.nlm.nih.gov/32176800/) and [repeated crossover guidance](https://pubmed.ncbi.nlm.nih.gov/25976162/). Local requirements still need separate assessment.

## What changes between conditions?

Choose one acceptable instrumental piece per listener from material cleared for this use. Use the same arrangement, starting tempo, duration, playback path, loudness limit, posture, instructions, sensor wear and display in both conditions. Avoid showing a pulse or score. The instructions invite ordinary listening, without trying to control the signal.

| Condition | How the tempo changes | Why include it? |
| --- | --- | --- |
| **A · Live** | A recent, quality-checked pulse trend changes tempo slightly at phrase boundaries. | Uses the listener's current measurements. |
| **B · Matched replay** | The same sound system replays a previously saved schedule of tempo changes for this listener and piece. Current readings cannot drive the sound. | Retains motion and personal fit while breaking the live connection. |
| **Optional benchmarks** | Familiar self-chosen music without changes, or quiet for the same duration. | Estimates the practical value of either version relative to simpler choices. Neither isolates contingency. |

**An example rule to challenge.** At each phrase boundary, compare the median valid pulse rate over the prior 30 seconds with the pre-listening baseline. A rise of 10 beats per minute would request a 2% increase in tempo, a fall of 10 a 2% decrease. Limit the total change to ±4% of the starting tempo, or a narrower listener limit. Ramp by at most one percentage point per phrase. Keep pitch and gain fixed. This tests gentle following, without rewarding a lower pulse. Following a rise might also amplify discomfort. Check stability and stop behavior with synthetic signals before considering use with anyone.

**Making replay credible.** In a separate calibration phase, obtain explicit permission to retain a small pool of the listener's tempo schedules privately. Use the same rule and piece. Keep only the necessary change timings and amounts, treat them as sensitive, and exclude calibration ratings from analysis. Select a schedule without reference to current measurements or outcomes, using a locked rule and, where possible, without reuse. This allows B to come first. Replaying today's A later would force one order.

Before evaluation, specify tolerances for duration, average tempo, range, amount and speed of change, sound level and fallback time. Compare the delivered versions against these tolerances and report mismatches. This approach matches **distributions**, without guaranteeing identical audio. A large acoustic difference weakens any claim about contingency. A preplanned audit should confirm that only A reads the live feature and that any planned change actually reached the audio output. Correlation alone cannot verify the connection.

## Order and measurement

1. **Plan for precision.** Before enrollment, choose the smallest worthwhile difference in calm with listener input. Justify the number of people and repeated pairs using plausible within-person variability, missingness, order effects and desired interval width. If adequate precision is infeasible, label the work a feasibility exercise.
2. **Counterbalance.** Use concealed random allocation to AB or BA in balanced blocks. For repeatability, plan multiple pairs per person on separate days, balancing order within person as well as across the sample. As an illustration, four pairs could include two AB and two BA in random order. Never force a further session following discomfort.
3. **One condition per visit.** Use similar times and setting, an agreed interval between visits, three quiet minutes, a baseline rating, then ten minutes of listening and immediate post-ratings. Specify baseline stability and rescheduling rules in advance. Record order, familiarity, fatigue, changes of context and possible carryover. Do not induce distress to create room for improvement. Report ceiling effects.
4. **Mask where possible.** Participants know that either version can occur. Give both the same neutral description. If feasible, keep assessors and analysts unaware of assignment. Record expectations before exposure and condition guesses with confidence after the primary rating. Debrief afterward. Do not assume masking worked.
5. **Keep any benchmarks separate.** If included, randomize their placement and prespecify their secondary comparisons. They are likely recognizable.

## What to measure

| Role | Measure |
| --- | --- |
| **One primary outcome** | “How calm do you feel right now?” from 0 (not at all calm) to 100 (completely calm), immediately before and after each condition. This proposed single item has no assumed clinical interpretation. |
| Key secondary outcome | “How activated or keyed up do you feel right now?” from 0 (not at all) to 100 (extremely). Report separately. A rise in calm alone cannot establish a reduction in perceived arousal. |
| Other secondary outcomes | Comfort, pleasantness, sleepiness, sense of control, preference, adverse experiences, early stops and willingness to use again. |
| Feedback and delivery checks | Pulse trend, validity flags, time since last reliable reading, delivered tempo, delay and time on fallback. Never count the control signal as independent evidence of calm. |
| Optional exploratory measures | Breathing, interval variability, skin conductance or EEG features if separately justified and consented. Define windows, artifacts and analysis before looking. No disease, trauma or tissue-repair outcomes. |

## Analysis that can return a negative result

For each visit compute **change = post − pre**. Within each pair compute **D = change with A − change with B**. A positive D favors live feedback. If calm rises 12 points with A and 10 with B, the extra change is **2 points**. These are hypothetical numbers.

Estimate the average within-listener difference with a 95% interval, weighting listeners equally. Preserve repeated measurements within each person. A prespecified model could include condition, visit order and period, listener-specific baselines and condition effects, and within-person dependence. Compare with the paired estimates. Never count heartbeats or overlapping windows as independent participants. Examine time trends, carryover and a first-period-only sensitivity analysis. For activation, a negative difference favors lower arousal.

- **Individual variation.** Estimate differences over repeated pairs with uncertainty. Check whether early differences, including worsening, recur on days held out in advance. Avoid ranking people by a single session or selecting subgroups after seeing the result. See [personalization and prediction](listener-control.md).
- **Signal loss.** Mark artifacts and stale input using prespecified rules. During A, revert to the agreed steady version or stop. During B, a sensor gap is logged and never steers the recorded pattern. Safety controls apply equally. Report any resulting imbalance in actual exposure and retain available ratings by assignment. A separate sensitivity analysis can examine periods meeting delivery criteria.
- **Missing reports.** Offer a voluntary rating after a stop only when welcome and safe. Keep an early rating distinct from the scheduled endpoint. Report missing outcomes and reasons by order and condition. Compare all available visits under explicit missingness assumptions with complete pairs and scenarios where missing ratings after distress were worse. Do not score a missing response as zero or discard someone for a bad sensor.
- **Interpretation.** Compare the interval with the prespecified worthwhile difference. A narrow interval confined to negligible effects undermines the case for sensing. A wide one spanning harm and benefit is inconclusive. If people reliably feel worse, report it and reconsider the design. An apparent advantage with failed masking or mismatched sound needs a better control. No result here would establish a neural mechanism or a clinical benefit.

## Data boundaries

Prefer on-device processing and transient raw signals. Collect only the agreed features, timings, ratings and safety information. Use coded records, keep consent and identity separately, restrict and encrypt access, and agree on retention, deletion, withdrawal and any limits after aggregation. No background collection, advertising, secondary profiling or sharing with third parties. A listener may refuse reuse.

For replication, describe the comparison, musical constraints, timing rule, allocation, analysis, deviations, losses and aggregate results including nulls and harms. Suppress identifying small groups. Keep individual records, tempo schedules, traces, free text and audio out of GitHub. A decision to pursue formal research or wider use is [separate](listener-control.md).
