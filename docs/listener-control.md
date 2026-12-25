# Personalization starts with the listener

[Home](../README.md) · [Sensor options](sensors.md) · [Study concept](study-concept.md) · [Evidence register](evidence-register.md)

A predictable beat might be reassuring to one person and irritating to another. A change that feels helpful today might feel distracting tomorrow. Those possibilities call for explicit choices and repeated observations. These are design goals for future evaluation. See the [listening guide](listening-guide.md) for the current solo prototype, which uses manual input or an optional camera instead of watch integration.

## What a listener could choose

| Decision | Proposed choices and defaults |
| --- | --- |
| Goal | Ask first. Examples include feeling calmer, enjoying a familiar sound, or simply listening. Keep the goal visible and editable. Only a voluntarily chosen calm goal belongs in the proposed calm comparison. |
| Music | Preview a passage. Choose or exclude sounds, instruments, vocals, genres, abrupt changes and tempo ranges. Allow a steady version, silence or an exit without asking why. Respect exclusions even if a model predicts a benefit. |
| Sensing | Start with ordinary playback, no sensor and no account requirement. Offer a separate opt-in for a compatible watch. Explain the measurement, how it changes sound and what is retained. If the signal is unreliable, return to steady playback or stop as chosen. |
| Boundaries | Let the listener limit or lock tempo and set a comfortable volume cap. Change one feature slowly within the agreed range. Do not raise volume automatically. Provide immediate pause, mute, stop, disable adaptation, disconnect and delete controls. Turning sensing off ends acquisition. |
| Access | Provide large labeled controls, keyboard and switch access, screen-reader support, high contrast, scalable text and reduced motion. Make instructions and status available as text and optional speech. Never require color, a heartbeat graphic, a precise gesture or hearing a cue to stop. Offer a non-wrist control. |

Use [WCAG 2.2](https://www.w3.org/TR/WCAG22/) as an accessibility reference and evaluate the actual controls with people who use assistive technology before considering release. A person who cannot or does not want to wear a device should still have plain playback. If music itself is unwelcome or inaccessible, offer quiet or an exit. A different modality would require its own evaluation.

**The person listening controls the goal.** No hidden adaptation, monitoring by another person, remote selection of an emotional target or scoring someone for a third party. A research participant may agree in advance to temporarily masked feedback order. They still know the two possibilities, what is being sensed, and how to stop.

## Does a personal effect repeat?

1. **Calibrate separately.** Record only permitted preferences and limits. In a future approved study, use separate familiarization data to set the baseline, a small menu of candidate settings and signal-quality rules. Freeze one rule before comparison. Keep calibration outcomes out of the evaluation.
2. **Repeat the comparison.** For each willing listener, randomize several live/replay pairs on different days. Balance order. Estimate each pair's difference in calm change. Examine time, baseline, familiarity, sleepiness, signal loss and order alongside it. Include unpleasant and stopped sessions in the account.
3. **Try to predict later days.** Use only earlier sessions to predict the next rating or difference. Compare with the person's past mean, their pre-session rating and a preference-only rule. Score errors on entire later sessions held aside in advance. Compare a personal rule with a common rule. Do not split neighboring seconds of the same recording between training and evaluation.
4. **Let the finding fail.** Show uncertainty and stability across days, including no benefit and worsening. If a pattern disappears, changes sign or only appears after searching many signals, call it unconfirmed. Do not select “responders” after seeing the results. If context or measurements drift, pause adaptation, offer plain playback and evaluate any revised rule on new days.

A group average can hide different experiences. A single striking session can also mislead. [Repeated crossover reporting guidance](https://pubmed.ncbi.nlm.nih.gov/25976162/) gives a useful way to document timing, carryover and individual comparisons. Any public report here would be aggregate and privacy-reviewed.

## Optional mathematical perspective

Let $x_t$ be a listener's unobserved state, $h_t$ their relevant history, $u_t$ the music, $c_t$ the context and $y_t$ the available sensor features. One possible description is

$$
x_{t+1}=F_i(x_t,h_t,u_t,c_t)+w_t, \qquad y_t=G_i(x_t,c_t)+v_t.
$$

The index $i$ allows listeners to differ. The terms $w_t$ and $v_t$ represent unmodeled changes and measurement noise. A separate report $r_{i,s}$ records comfort in session $s$ alongside the primary calm rating. No assumption equates either rating to a sensor or identifies a particular neural circuit.

Suppose the tempo adjustment is $u_t=k y_{t-1}$ within the permitted range. Even if the listener is completely unaffected by the music, the controller alone gives $\mathrm{Cov}(u_t,y_{t-1})=k\,\mathrm{Var}(y_{t-1})$ before clipping. Persistence in the signal can extend that correlation forward. Movement or breathing can influence several measurements together.

- **Prediction** asks whether the history improves estimates on later days, for example by reducing mean absolute error against the simple baselines above. A good prediction can rely on a cue that has no causal influence.
- **Intervention** asks whether assigning live control instead of a prerecorded trajectory changes reported calm. Random order, comparable sound and protection against carryover make that contrast interpretable. Report the size and uncertainty of the difference.
- **Mechanism** asks which internal process produced it. Many hidden systems can generate similar observations. Neither prediction nor a positive randomized contrast identifies the amygdala, a trauma history or a particular neural oscillator.

In [one human listening experiment](https://pubmed.ncbi.nlm.nih.gov/19569263/), some cardiovascular rhythms aligned with musical phrases. A future timing question could ask whether exhalation onsets cluster at particular phases of a repeating phrase more than in time-shifted controls and matched playback. Specify the phase, lag and timing accuracy in advance. If breathing drives the music, some alignment is built in. Compare independent playback too. Harmonic resonance, coupled neural oscillators and “stuck” clusters of neurons remain speculative explanations. This project has no direct measurement of them.

## From a technical demonstration to evidence

1. **Evidence review** — revisit sources, challenge the comparison and improve the design.
2. **Technical demonstration** — use simulated signals and replayed synthetic trajectories before evaluating any device. Stress-test delays, gaps, feedback instability, restart, volume limits and accessible stop controls without personal data.
3. **Voluntary safety and usability evaluation** — only after independent review, permission and consent. Evaluate comfort, accessibility, privacy and whether people can reliably stop. Pause for unexpected distress or control failures.
4. **Exploratory evaluation** — consider the [counterbalanced study](study-concept.md) only if the earlier work justifies it. Start with the simplest usable sensor. Consider EEG only if a separate, matched comparison against the simpler option shows repeatable added value worth its burden.
5. **Decision about wider use** — require reproducible benefit for the stated use, tolerability, independent accessibility and privacy checks, and transparent limitations. If plain playback performs as well or is preferred, leave adaptation out. Stopping the project is a valid outcome.
