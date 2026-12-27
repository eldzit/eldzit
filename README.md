# HandsFree

**One tap. Continuous conversation. No typing.**

HandsFree is an Android prototype for people whose hands or attention are occupied by everyday tasks. A user taps a small floating dot once, speaks naturally, hears the AI response, and the app automatically returns to listening for the next turn.

## The problem

Most mobile AI assistants still require repeated touch interaction: opening an app, entering voice mode, tapping a microphone, sending a turn, and restarting voice mode for the next question. This is inconvenient when someone is cooking, carrying something, doing practical work, or has difficulty using touch controls.

## MVP goal

Demonstrate one complete, reliable hands-free interaction loop:

1. One tap on the floating dot starts a voice conversation.
2. Voice activity detection automatically detects when the user has finished speaking.
3. Speech is transcribed and sent to a conversational AI with the session context.
4. The answer is spoken aloud.
5. After playback, the assistant automatically listens for the next turn.
6. The user can explicitly end the session using the floating control or the foreground notification.

## Planned technical differentiator

**Barge-in / voice interruption:** allow the user to start speaking while the assistant is talking, stop the current response, and process the new utterance. This is planned work and is not claimed as complete until it is implemented and tested on a physical Android device.

## Initial technology

- Android / Kotlin: floating overlay, microphone capture, voice activity detection, audio playback.
- Node.js / Express: authenticated voice endpoint and conversation session.
- Speech-to-Text, conversational LLM, and Text-to-Speech providers.
- PostgreSQL: multi-turn conversation context.

## MVP boundaries

This is a hackathon prototype, not a production service. The first version deliberately excludes MCP connectors, screen understanding, external actions, complex memory features, marketplace integrations, and broad production operations.

The prototype will request microphone and overlay permissions transparently, show an active microphone/foreground-service indicator, and listen only after the user explicitly starts a session.

## Prior-work disclosure

HandsFree builds on the developer's earlier Eldzit Android voice-assistant work. The original floating overlay and multi-turn hands-free conversation loop predate Cosmo Hacks and are not claimed as new hackathon work. The new project will disclose reused components and clearly identify features implemented during the official Cosmo Hacks build window. See [Prior Work Disclosure](docs/PRIOR_WORK_DISCLOSURE.md).

## Current development status

- [x] Existing empty public GitHub repository repurposed as the HandsFree project workspace.
- [x] One-tap conversation activation added to a dedicated development branch of the original codebase; Android CI and device verification are pending.
- [ ] Minimal Android source migration.
- [ ] End-to-end MVP verification on a physical Android device.
- [ ] Barge-in / voice interruption.
- [ ] Demo recording and final Devpost submission.

## Build and demo

Build instructions, required environment variables, and the working demo link will be added alongside the migrated source code. No API keys or production credentials belong in this repository.
