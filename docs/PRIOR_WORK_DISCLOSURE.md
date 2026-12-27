# Prior Work and Hackathon Contribution Disclosure

This document distinguishes the developer's pre-existing work from work added for Cosmo Hacks 2026.

## Pre-existing work

HandsFree is derived from the developer's earlier project, Eldzit, a native Android floating voice assistant.

The following components existed before the Cosmo Hacks build window and are reused as a foundation:

- Android floating overlay and draggable assistant dot.
- Android microphone capture and local voice activity detection.
- Sequential multi-turn conversation loop: capture a spoken turn, process it, play the answer, then resume listening.
- Backend speech transcription, conversational AI, and text-to-speech pipeline.
- Server-side conversation sessions and stored multi-turn context.

The original hands-free conversation implementation was committed to the private Eldzit repository on **5 November 2026**:
https://github.com/eldzit/eldzit-full-code/commit/87155ca2b0b98f1083fea574c48041f1221cb52f

The developer also reports that the earlier Eldzit product was previously entered in the AIGC Singapore qualifying national round under the Mobility theme and received a Bronze Medal. This is prior-project history, not a result from Cosmo Hacks.

## Work added during the Cosmo Hacks build window

The official Cosmo Hacks build window is December 19, 2026 at 10:00 AM CST through January 18, 2027 at 4:00 PM CST.

The following change was made during the build window in the separate development branch:

- **One-tap activation:** while idle, one tap on the floating dot starts a continuous hands-free conversation.
- **Long-press termination:** while a conversation is active, a long press ends it.

Development commit:
https://github.com/eldzit/eldzit-full-code/commit/3548c34667eeb6088b8b144e54540afe0dc2360c

Android CI and physical-device verification for this change are pending.

## New functionality being developed for this submission

The principal new technical contribution planned for this hackathon is **Barge-in / voice interruption**:

- Continue monitoring the user's voice while the assistant is speaking.
- Detect a new user utterance during playback.
- Stop the current speech output promptly.
- Capture and process the new request without requiring a screen tap.
- Preserve the conversation context across the interruption.

This feature will only be described as implemented after it works in the submitted build and is demonstrated on a physical Android device.

Additional hackathon work may include clearer listening/speaking states, explicit microphone-session controls, accessibility feedback, and a focused task demo.

## Transparency

The pre-existing Eldzit code is not claimed as new Cosmo Hacks work. The submission will identify the reused components and show the new work through dated commits, a working demo, and this disclosure.

The developer should obtain written confirmation from the organizers that this extension of a previously submitted competition project is eligible before final submission.