# HandsFree MVP Specification

## Target user and problem

People doing everyday tasks with occupied hands or limited ability to interact with a touchscreen need a way to start and continue an AI conversation without repeatedly opening an app, tapping a microphone, or typing.

Initial demo scenario: a person preparing a meal asks for step-by-step help, listens to the answer, and asks natural follow-up questions without handling the phone.

## MVP acceptance criteria

1. The app has a visible, draggable floating dot over other apps after one-time user setup.
2. One tap while idle starts a continuous voice conversation.
3. The app visibly indicates when the microphone is active and uses an Android foreground-service notification.
4. Voice activity detection determines when a user turn ends.
5. The backend transcribes the utterance, sends it to the conversational model with prior turns, and returns spoken audio.
6. When the answer finishes, the app automatically resumes listening.
7. Follow-up questions retain the same conversation context.
8. The user can end the session explicitly through a long press or the foreground notification action.
9. The demo works on a physical Android device and is recorded in a 2–3 minute video.

## New-work acceptance criteria

### One-tap activation
- Implemented in development branch on 2026-12-27.
- Android CI and device verification pending.

### Barge-in / interruption
- While TTS is playing, detect a new user's speech.
- Stop current playback without waiting for the full answer to finish.
- Capture the new utterance and send it as the next turn.
- Prevent the assistant's own speaker output from being mistaken for user speech (test echo cancellation / audio routing).
- Do not mark as complete until verified on the target physical device.

## Explicitly out of scope for the hackathon MVP

- Production-scale availability or thousands of simultaneous users.
- App Store / Play Store publication.
- MCP integrations, OAuth connector marketplace, and external tool execution.
- Screen understanding and screenshot analysis.
- External actions, calendar/file integrations, and approval workflows.
- Cross-session long-term memory and memory graph.
- Multiple providers and complex operational dashboards beyond what is needed for the demo.
- Broad device compatibility claims without actual testing.

## Reuse boundary

The previous Eldzit overlay, audio capture, VAD, voice backend, and conversation history system are pre-existing foundations. The submission must disclose them. New Cosmo Hacks work must be isolated in dated commits and demonstrated separately.

## Demonstration sequence

1. Show the phone on a screen other than the HandsFree app.
2. Tap the floating dot once.
3. Ask a natural question without typing.
4. Let the assistant answer aloud.
5. Ask a follow-up immediately after playback.
6. Demonstrate preserved context.
7. Demonstrate ending the session.
8. If Barge-in is complete and reliable, interrupt an answer by speaking; otherwise do not claim this feature.

## Safety and privacy

- No microphone capture before explicit user activation.
- Show a clear listening indicator and Android foreground notification.
- Stop microphone capture when the session ends.
- Keep provider keys on the backend, never in the APK or public repository.
- Use a clear microphone-permission explanation during one-time setup.
