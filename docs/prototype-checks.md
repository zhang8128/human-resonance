# How the listening prototype works

[Home](../README.md) · [Player source](../index.html) · [First listen](listening-guide.md) · [Sensor limits](sensors.md)

## The signal path

The single file contains the user interface, a procedurally drawn landscape, the original score and its synthesizer. It has no external assets, libraries, fonts or analytics. The [Web Audio graph](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices) starts after a deliberate play gesture. A seeded note pattern drives synthesized keys and sustained tones with shaped envelopes, stereo placement, filtering and a locally generated reverb tail. Compression and a low initial gain limit the digital output. Physical loudness still depends on the device.

1. Manual maps the energy slider to a value between −1 and 1. Demo generates a slow synthetic wave. Camera uses the trend below. All three are scaled by sensitivity. The calm rating is independent.
2. Every 100 milliseconds the current control moves 10.5% of the distance to the target, with each step capped at 0.072 in either direction. For a control value *v*, the next half-beat uses a tempo of **64 + 12v** beats per minute. The range is 52–76. The low-pass filter and likelihood of additional notes also respond. There is no automatic volume boost.
3. Replay uses the saved control values with the original sound and the same deterministic musical choices. It never requests a camera or consults a fresh input. Only the latest original of at least two seconds and its most recent comparison are kept. A manual stop trims the saved duration to whole 100 ms steps. Volume and mute remain under independent control. This matches the musical controls, without promising an identical waveform on every device.
4. Stop releases the video tracks, clears the color buffer, fades the audio and closes the audio context. Hiding the page interrupts playback. A camera permission request that resolves after cancellation is discarded and any returned [tracks are stopped](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/stop). Clear session forgets the musical pattern and ratings while respecting the volume setting.

## What camera mode measures

The prototype averages the color of a fixed forehead rectangle in the preview. It uses a rolling window of roughly ten seconds, normalized color differences inspired by [projection-based remote PPG](https://pubmed.ncbi.nlm.nih.gov/28113245/), linear detrending and a tapered spectral scan at the observed frame times. It rejects gaps, severe brightness changes, low variation, excessive variation and competing peaks. Several recent estimates must agree before the first reference is set.

A change of 16 estimated beats per minute from that reference would reach full input magnitude before sensitivity and smoothing. The internal search and acceptance ranges are **engineering choices**. They do not establish physiological norms. Losing confidence targets the steady setting. The music follows a slow, delayed estimate and does not synchronize individual notes to heartbeats.

A periodically changing light can mimic a pulse. This implementation has no independent test for a face or for the biological origin of a rhythm. Never use the indicator to judge health, emotional state or signal accuracy. A real-camera comparison against synchronized reference measurements remains open.

## Checks performed on 2026-12-25

All inputs were artificial. These checks ran locally outside the standalone file. No volunteers, biological measurements, real camera, microphone or speaker playback were used.

| Check | Method and observed result |
| --- | --- |
| Offline synthesis | Rendered 12-second stereo buffers at 44.1 kHz with [OfflineAudioContext](https://developer.mozilla.org/en-US/docs/Web/API/OfflineAudioContext). All three palettes produced finite, nonzero samples. The largest absolute sample across these test cases was below 0.25 on a unit scale. Zero gain gave silence. Changing the control altered the waveform. |
| Manual and replay | In muted headless Chromium, moved the energy slider by keyboard from maximum to minimum, checked tempo and smoothing bounds, toggled mute and compared the replay control sequence with the original. Tested complete and shortened replay, missing and zero scores, a known rating difference, and clearing. |
| Synthetic optical windows | Applied regular color fluctuations corresponding to 60, 74, 96, 120 and 129 cycles per minute, sampled about 15 times per second. Estimates were within two cycles per minute. Flat, clipped, dark, interrupted, common-brightness-only and noisy test windows returned no estimate. |
| Browser camera path | Replaced the media request with a browser-generated color surface. A 1.20 Hz green fluctuation was accepted, a change toward 1.38 Hz increased tempo, and a black frame sequence returned it to 64 BPM. Tested denial, late permission, disconnection, input change, disabling and page hiding. Mock tracks ended and contexts closed. |
| Start and stop | No audio or media request on load. Checked Escape, the floating stop control, stop from help and the end of a full one-minute synthetic session. The latter retained 600 musical steps. |
| Privacy and layout | Observed no additional network requests or browser storage entries in tested sessions. Checked Chromium and WebKit layouts at widths of 320, 390, 768, 1,060 and 1,320 pixels. No horizontal overflow in the checks. |

## How to challenge these results

For an independent technical replication, keep system audio disconnected and use an isolated browser with a silent output sink. Use synthetic video and replace the media request before loading the page. Reproduce the cases above, including permission resolving **after** Stop. Check muted and full-scale digital renders separately. Verify the original and replay arrays at the same elapsed times, and vary the delay, room-light simulation and dropped frames. Report browser version, settings, failed checks and the test method without supplying personal recordings.

These checks do not establish acoustic comfort, reliable pulse detection on real skin, equal performance across users, compatibility with every browser or any calming effect. An instrumented [crossover study](study-concept.md) would require separate review. The order, timing, slider range and rating scale in the player differ from that proposal.
