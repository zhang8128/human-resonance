# Human Resonance

**Does music that responds to your body help you feel calmer than equally varied music playing on its own?**

Imagine hearing the same instrumental piece on two days. On one day, small changes in tempo follow your recent pulse. On the other, the music follows a pattern saved during an earlier session. Both versions move. Only one responds to you **now**. That live connection is called *contingency*.

The hypothesis is that live feedback adds a noticeable increase in self-reported calm. Replay could work just as well. A changing tempo could also feel intrusive, especially to someone who wants predictable sound. We want to know whether any difference repeats for the same listener on other days.

## Try the listening prototype

1. Open [index.html](index.html) on GitHub, select **Download raw file**, then open the downloaded HTML in a current desktop browser. It runs offline without an installation or account.
2. Start with low device volume. Pick a sound with the arrows, select **1 min**, optionally rate your calm, then press **Play**. Move **Energy** or use its arrow keys. Set **Sensitivity** to zero for steady music. Stop at any time.
3. Choose **Replay** after a listen to hear its musical changes without live input. The original always comes first in this tool. Your optional before and after ratings describe your experience. They cannot tell you what caused it.

The player synthesizes original instrumental music. **Manual** needs no hardware. **Demo** uses an artificial signal. **Camera** is optional and experimental. It attempts to estimate changes in pulse from color variation in a small region of the image. A poor signal returns the music to a steady pace. No microphone, face identification, uploads or analytics. Clear the session or close the tab to discard the musical pattern and ratings.

[Listening guide, privacy and local camera setup](docs/listening-guide.md) · [Technical checks and limitations](docs/prototype-checks.md)

**Status · 25 December 2026.** Open research and a solo prototype. No enrollment or human study. The player has been checked with synthetic inputs only. There is no claim of diagnosis, treatment, healing or disease prevention.

## Printable reading

- [Research brief · 10 pages, PDF](docs/reports/Human-Resonance-Research-Brief.pdf) reviews the evidence and the proposed comparison.
- [Signal guide · 4 pages, PDF](docs/reports/Human-Resonance-Signal-Guide.pdf) compares sensing options and includes a listening checklist.

The reports capture the research planning stage. The listening guide describes what the current prototype actually does.

## What would count as evidence?

The main comparison is the change in a listener's calm rating with **adaptive music versus matched replay**, in randomized order. A separate rating asks about activation. A slowing pulse, changing brain rhythm or preference for a track cannot substitute for the listener's answer. Self-chosen music and quiet could help tell whether either version is worth using.

- [What other groups have tested](docs/prior-work.md) compares heart-rate, EEG and brain-imaging feedback with fixed music, random feedback and replay. One [sham-controlled experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC8445968/) found that participants could learn to change an EEG rhythm without a detectable extra relaxation benefit.
- [Study concept](docs/study-concept.md) specifies the comparison, outcome, missing observations and what a negative result would mean.
- [Listener choice and accessibility](docs/listener-control.md) starts with ordinary playback and optional sensing. It separates personal preferences from evidence that adaptation helps.
- [Sensor feasibility](docs/sensors.md) compares watch, chest strap, breathing belt, skin conductance, scalp EEG, camera pulse and voice. Its [screening checklist](docs/sensors.md#quick-screen-before-a-pilot) starts without volunteers.
- [Biomedical context](docs/biomedical-context.md) examines stress, gut repair, marrow cells and cancer. These questions require different evidence from a listening experiment.
- [Manual evidence register](docs/evidence-register.md) links each claim to its sources, limitations, review date and a question that could change the conclusion.

## Why ask the listener?

[Fight, flight and freezing](https://pubmed.ncbi.nlm.nih.gov/28242739/) can occur without a deliberate decision. In a [human threat experiment](https://pubmed.ncbi.nlm.nih.gov/26408036/), freezing came with a slower heart rate and increased skin conductance. A system that rewarded a lower pulse could mistake fear for calm. A wearable cannot tell us someone's history or read out their limbic state.

The listener decides whether to use any feedback and can mute, turn off sensing or stop. A finding that simpler playback works as well, or that some listeners consistently feel worse, would be useful.

## Contributing

[Corrections, contradictory studies, accessible designs and reproducible null results](CONTRIBUTING.md) are welcome. Keep submissions about public evidence and methods. Please leave personal accounts, health information, recordings and sensor traces out of this repository, including public discussions.

Original contributions are available under the [MIT License](LICENSE). Linked papers, product documentation, recordings and other third-party works remain under their own terms.
