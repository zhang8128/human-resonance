# A first listen

[Home](../README.md) · [Single-file player](../index.html) · [Technical checks](prototype-checks.md)

You can try the music without any sensor or permission. Allow a minute or two in a place where you can stop comfortably. Keep the tab in view. Nothing starts until you press Play or explicitly enable the camera.

## Start with your hands

1. On GitHub open [index.html](../index.html), use **Download raw file**, and open the file in a current browser. The GitHub code viewer shows source. A downloaded copy named **Human-Resonance.html** works the same way. Use a desktop browser if a mobile file preview blocks scripts.
2. Start with low device volume. Use the arrows to choose **Stillwater**, **Daybreak** or **Moonrise**. Select **Manual** and **1 min**.
3. If useful, select a calm rating from 0 to 10 before listening. On a phone, scroll down for the scale. Tap an answer again to clear it. Ratings never control the music.
4. Press **Play**. Drag **Energy** slowly, or focus the slider and use the arrow keys. Higher energy increases tempo and brightness. **Sensitivity** sets how much influence the input has. Zero gives a steady version. The BPM number is the **music's tempo**.
5. Press **Stop** or Escape at any time. Mute silences the output while the session continues. Turning off the camera ends sensing. Stop ends both audio and camera. Hiding the tab stops the session as a precaution. Stop if the experience becomes unpleasant.

## Try one comparison

After at least two seconds, stopping preserves the latest musical changes in this tab. Optionally rate your calm again and press **Done**. Select **Set up replay** or **Replay**, rate again if desired and press **Play**. Keep the same listening volume if comfortable. Let the replay finish for an equal-duration comparison.

The player repeats the original sound, notes and timing controls with the live link removed. You still control volume and stop. It displays the change from before to after for each listen and subtracts replay change from original change. A missing rating stays blank. It flags an incomplete replay. A new original replaces the previous pair. **Clear session**, a reload or closing the tab discards the comparison.

The original always comes first, so familiarity, expectations, timing and settling in could explain a difference. Manual compares your own control with replay. Demo compares an artificial input with its replay. Neither uses physiology. Even in camera mode, one pair cannot show whether the feedback helped. The [proposed study](study-concept.md) would need independent review, consent, separate calibration and randomized order.

## Two other inputs

**Demo** applies a synthetic wave. Try it to hear the range of changes without moving a slider. The player never silently switches to this signal.

**Camera** is a rough optical experiment. Only enable it in private with no other people in view. Select **Camera**, then **Enable camera**, then allow the browser request if you choose. Hold the device still. In steady, diffuse light, align uncovered forehead skin with the dashed box. Wait about 15–20 seconds for a consistent rhythm. The idle preview ends after one minute. A rising trend makes the piece quicker and brighter. A falling trend does the reverse.

- The camera estimates changes relative to its first stable window. It does not recognize faces, infer emotion or report a medical pulse measurement. Lighting, display flicker, skin appearance, motion and the camera itself can mislead it. A detected rhythm might be an artifact.
- If the signal is poor, the music tends back toward its starting pace. No need to keep trying. Turn the camera off, stop or use Manual. Switching input stops the current listen. Stop and Replay both release the camera.
- There is no microphone, voice, Apple Watch or EEG integration. Raw frames are used transiently for the local preview and color calculation. The player never records or uploads media. Short-lived numerical estimates stay in memory. The musical trajectory may indirectly reflect a pulse trend, so keep the tab private. Browser permission settings can persist independently.

## If the camera is unavailable

Camera access depends on the browser, operating system and a [secure context](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia). If the local file is blocked, Manual, Demo and Replay still work. An optional desktop alternative with Python 3 is to put **only the HTML** in a new folder. From that folder, run the following [loopback-only server](https://docs.python.org/3/library/http.server.html).

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/` on the same device and select the file if a directory appears. Stop the server with Control+C when done. This does not make the camera mandatory. You can revoke browser permission at any time.
