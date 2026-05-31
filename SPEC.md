# Local Speech-to-Text for macOS - Product Specification

## 1. Product Summary

The app is a native macOS speech-to-text utility for fast, private, system-wide dictation. A user presses a global shortcut, speaks naturally, releases or toggles the shortcut, and the app inserts the resulting text into the currently focused text field in any macOS app.

The first version must use local models only. Audio, transcripts, prompts, and history must stay on the user's Mac. There is no cloud transcription, no cloud language-model cleanup, and no external API dependency in the core product.

The intended experience is similar to Superwhisper's core dictation loop: start recording from anywhere, speak naturally, and have cleaned-up text appear at the cursor. Superwhisper also includes mode switching, context-aware formatting, app-aware output, history, and offline operation. This product should match the high-quality system-wide dictation workflow while deliberately limiting the first release to local models and local processing.

## 2. Goals

1. Provide reliable system-wide dictation on macOS.
2. Let users trigger dictation with a Superwhisper-like shortcut behavior while allowing any custom shortcut.
3. Paste or insert dictated text into any active app that accepts text input.
4. Run transcription locally using downloaded on-device speech models.
5. Produce readable text with punctuation, casing, paragraph breaks, and light cleanup.
6. Offer mode-based output presets, with all processing local.
7. Preserve user privacy by default and by design.
8. Keep the app fast enough to become a default input method for messages, email, notes, documents, browsers, terminals, and coding tools.

## 3. Non-Goals for First Release

1. No cloud transcription.
2. No cloud LLM rewriting.
3. No account system.
4. No team, enterprise, billing, sync, or web dashboard.
5. No iOS, Windows, or browser extension support.
6. No meeting bot or remote meeting attendance.
7. No multi-speaker diarization requirement.
8. No always-listening wake word.
9. No medical, legal, or regulated-industry compliance claims.
10. No full voice-command automation beyond dictation and selected-text transformation.

## 4. Target Users

### Primary Users

1. Mac users who write frequently in many apps.
2. Developers using Cursor, Xcode, VS Code, terminals, issue trackers, chat tools, and AI coding assistants.
3. Knowledge workers writing email, Slack, documents, notes, and browser forms.
4. Users who want private offline dictation without sending voice data to cloud services.
5. Users with repetitive strain or fatigue who want to reduce typing.

### Secondary Users

1. Multilingual users who dictate in more than one language.
2. Writers capturing longer thoughts into notes or drafts.
3. Power users who want per-app shortcuts, modes, and automation hooks.

## 5. Core User Experience

### Primary Dictation Flow

1. User places the cursor in any text field in any macOS app.
2. User presses the configured global dictation shortcut.
3. App starts recording immediately and shows a small recording overlay or menu bar state.
4. User speaks naturally.
5. User releases the shortcut, presses it again, or clicks stop depending on shortcut mode.
6. App transcribes locally.
7. App optionally applies a local cleanup or mode transform.
8. App inserts the final text at the original cursor location.
9. App stores the transcript locally in history if history is enabled.

### Expected Feel

The app should feel like a system input layer, not a separate transcription workspace. The user should not need to manually copy text from an app window for ordinary use. The main interaction should be shortcut, speak, inserted text.

## 6. Shortcut Behavior

### Required Shortcut Modes

The app must support at least three global shortcut behaviors:

1. Hold to Record
   - Recording begins when the shortcut is pressed.
   - Recording stops when the shortcut is released.
   - Text is inserted automatically after transcription.
   - This should be the default because it matches fast push-to-talk dictation.

2. Toggle Recording
   - First shortcut press starts recording.
   - Second shortcut press stops recording.
   - Useful for longer dictation.

3. Press to Start, Escape to Cancel
   - Shortcut starts recording.
   - A visible overlay allows Stop and Cancel.
   - Escape cancels without inserting text.

### Custom Shortcut Requirements

1. User can choose any valid global macOS keyboard shortcut.
2. App must detect shortcut conflicts where macOS APIs allow it.
3. App must provide clear feedback when a shortcut cannot be registered.
4. App must allow separate shortcuts for:
   - Start dictation.
   - Toggle dictation.
   - Cancel dictation.
   - Cycle mode.
   - Open mode picker.
   - Repeat last dictation insertion.
   - Copy last transcript.
5. Optional later feature: assign a specific shortcut to a specific mode.

### Default Shortcuts

Proposed defaults:

1. Hold to Record: `Option + Space`
2. Toggle Recording: disabled by default
3. Cycle Mode: `Option + Tab` while recording overlay is active
4. Cancel Recording: `Escape`

Defaults must be configurable during onboarding and in settings.

## 7. Text Insertion and Paste Behavior

### Required Behavior

The app must insert text into the app and field that were active when recording started. It should work in:

1. Native macOS text fields.
2. Browsers.
3. Electron apps.
4. IDEs and code editors.
5. Terminal input fields.
6. Chat apps.
7. Email clients.
8. Document editors.

### Insertion Strategy

The product should support multiple insertion methods and choose the most reliable one:

1. Clipboard paste fallback:
   - Save current clipboard contents.
   - Put transcript on clipboard.
   - Trigger paste into the target app.
   - Restore prior clipboard contents after insertion when possible.

2. Accessibility text insertion where available:
   - Use macOS Accessibility APIs for compatible fields.
   - Prefer this when it is more reliable than simulated paste.

3. Keystroke typing fallback:
   - Type text directly only when paste is unavailable or blocked.
   - This may be slower and should be reserved for edge cases.

### Insertion Requirements

1. Preserve focus on the original target app.
2. Do not steal focus permanently.
3. If insertion fails, keep the final text available in the app and on the clipboard.
4. Show an actionable error if permissions are missing.
5. Avoid losing user clipboard contents.
6. Provide a setting for whether dictated text should replace selected text or insert at cursor.
7. Support automatic trailing spaces when appropriate, configurable by user.
8. Support "copy only" mode for apps where insertion is undesirable.

## 8. macOS Permissions

The app will require clear onboarding for:

1. Microphone access.
2. Accessibility permission for global input, focus detection, and paste automation.
3. Input Monitoring permission if required for global hotkey or key release handling.
4. Automation permission if Apple Events are used for app switching or paste behavior.

The app must include a permission health screen that shows:

1. Permission name.
2. Current status.
3. Why it is needed.
4. Button to open the relevant macOS Settings pane.
5. Test action to verify recording and insertion.

## 9. Local Model Requirements

### Speech Recognition

The first version should support local speech recognition models only. Recommended model family:

1. Whisper-compatible models through a native local runtime.
2. Apple Silicon acceleration where available.
3. Quantized model variants for speed and disk efficiency.

The app should support multiple model sizes:

1. Fast model for low latency.
2. Balanced model for everyday accuracy.
3. Accurate model for long-form dictation and accents.

Model management must include:

1. Download model.
2. Delete model.
3. Show disk size.
4. Show estimated speed and accuracy tier.
5. Show whether the model is installed.
6. Set default model.
7. Per-mode model selection.

### Local Text Cleanup

Because no cloud LLMs are allowed in the first release, cleanup must be local. The app should support:

1. Whisper punctuation and casing when available.
2. Local post-processing rules for common dictation cleanup.
3. Optional local language model cleanup if bundled or user-installed local models are supported.
4. Custom vocabulary and replacements.
5. Spoken punctuation normalization.
6. Email and URL formatting.
7. Filler-word removal as an optional setting.

The app must be honest in UI and documentation that local-only cleanup may be less contextually intelligent than cloud-based rewriting.

## 10. Modes

Modes are reusable dictation profiles that define how speech becomes final text. The first version should include modes, but all mode behavior must be local.

### Built-In Modes

1. Plain Dictation
   - Minimal transformation.
   - Best for names, technical terms, and exact speech.

2. Clean Dictation
   - Adds punctuation, casing, removes obvious filler words, and lightly fixes grammar.
   - Default mode.

3. Message
   - Short, conversational output.
   - Avoids overly formal structure.

4. Email
   - More complete sentences and paragraphs.
   - Optional greeting/signoff disabled by default unless dictated.

5. Notes
   - Preserves structure.
   - Supports bullets when speech implies lists.

6. Coding Prompt
   - Preserves technical terms.
   - Avoids converting code-like phrases too aggressively.
   - Good for Cursor, Claude Code, terminals, issue trackers, and documentation.

### Mode Settings

Each mode must allow:

1. Name.
2. Description.
3. Speech model.
4. Language behavior.
5. Cleanup level.
6. Filler-word removal on/off.
7. Auto-paste on/off.
8. Copy-only on/off.
9. Spoken punctuation behavior.
10. Custom replacements.
11. Optional local prompt/template for future local LLM cleanup.

### Mode Switching

The app must support:

1. Menu bar mode selection.
2. Keyboard shortcut to cycle modes while recording.
3. Keyboard shortcut to open a mode picker.
4. Default mode setting.
5. Optional per-app default mode.

## 11. App Context

Superwhisper uses active app, selected text, and clipboard context for smarter output. This product should take a privacy-preserving, local-only approach.

### First Release Context

The app may locally use:

1. Active app name.
2. Bundle identifier.
3. Window title where accessible.
4. Whether selected text exists.
5. Selected text only when the user enables this setting.
6. Recent clipboard text only when the user enables this setting.

### Context Rules

1. Context never leaves the device.
2. Context capture is disabled by default except app name and bundle identifier.
3. User can inspect what context was used for a transcript.
4. User can disable context capture globally.
5. User can disable context capture for specific apps.

## 12. History

The app should include local transcript history.

### History Features

1. List of previous dictations.
2. Timestamp.
3. Mode used.
4. Target app name.
5. Duration.
6. Final transcript.
7. Raw transcript where available.
8. Copy transcript.
9. Re-insert transcript.
10. Delete individual item.
11. Clear all history.
12. Search history.

### Privacy Settings

1. History on/off.
2. Audio retention on/off.
3. Retention period:
   - Never save.
   - 1 day.
   - 7 days.
   - 30 days.
   - Forever.
4. Excluded apps where history is never saved.
5. Manual delete all local data.

Default should be transcript history on and audio retention off, unless user opts in.

## 13. User Interface

### Menu Bar App

The app should primarily live in the macOS menu bar.

Menu bar menu should include:

1. Start Dictation.
2. Current mode.
3. Mode selector.
4. Last transcript quick actions.
5. Open History.
6. Open Settings.
7. Permission status.
8. Quit.

### Recording Overlay

The recording overlay should be small, fast, and non-disruptive.

Required overlay states:

1. Idle.
2. Recording with waveform or level meter.
3. Processing.
4. Inserted successfully.
5. Copied but insertion failed.
6. Error.

Overlay controls:

1. Stop.
2. Cancel.
3. Mode picker.
4. Settings shortcut.

The overlay must not cover the text being edited when avoidable.

### Settings

Settings sections:

1. General.
2. Shortcuts.
3. Models.
4. Modes.
5. Insertion.
6. Privacy.
7. Permissions.
8. Advanced.

## 14. Onboarding

Onboarding must help the user reach first successful dictation quickly.

Required steps:

1. Explain local-only privacy model.
2. Request microphone permission.
3. Request Accessibility and related permissions.
4. Choose or download a default local speech model.
5. Configure primary shortcut.
6. Run test dictation.
7. Confirm text insertion works in a sample field.

Onboarding is complete only after the user has successfully recorded, transcribed, and inserted text at least once, or explicitly skips.

## 15. Performance Requirements

### Latency Targets

For short dictations under 15 seconds on Apple Silicon:

1. Recording start feedback: under 100 ms.
2. Stop-to-processing UI change: under 100 ms.
3. Transcription result with fast model: target under 1.5 seconds.
4. Transcription result with balanced model: target under 3 seconds.
5. Text insertion after transcript ready: under 300 ms.

For longer dictations, the app should show progress and never appear frozen.

### Reliability Targets

1. Global shortcut registration success must be reliable across app launches.
2. Dictation should not be lost if insertion fails.
3. App should recover cleanly from sleep/wake, audio device changes, and permission changes.
4. App should handle no-input and silence gracefully.
5. App should support at least 5 minutes of continuous toggle-mode dictation in MVP.

## 16. Language Support

First release should support languages provided by the selected local model runtime.

Required:

1. Automatic language detection if supported by model.
2. Manual language selection.
3. Per-mode language setting.
4. English as default UI language.

Not required in first release:

1. Cloud translation.
2. High-quality local translation.
3. Per-speaker language separation.

## 17. Custom Vocabulary and Replacements

The app should support user-defined text corrections to make dictation practical for names, companies, code terms, and domain vocabulary.

Features:

1. Global replacements.
2. Per-mode replacements.
3. Case-sensitive option.
4. Whole-word matching option.
5. Import/export replacements as a local file.
6. Suggested replacement from transcript correction history in later versions.

Examples:

1. "open AI" -> "OpenAI"
2. "cursor" -> "Cursor"
3. "jay son" -> "JSON"
4. "post grass" -> "Postgres"

## 18. Error Handling

The app must make failures recoverable.

Common errors:

1. Microphone permission missing.
2. Accessibility permission missing.
3. Shortcut conflict.
4. No focused text field.
5. Target app blocked paste.
6. Model missing.
7. Model failed to load.
8. Audio device unavailable.
9. Silence detected.
10. Transcription timed out.

Required error behavior:

1. Never discard the final transcript without user access.
2. Copy transcript to clipboard when insertion fails, unless disabled.
3. Show concise explanation.
4. Offer direct fix action where possible.
5. Log diagnostic detail locally.

## 19. Privacy and Security

### Privacy Principles

1. Local-first and offline-capable.
2. No audio leaves the Mac.
3. No transcript leaves the Mac.
4. No analytics containing dictated text.
5. No hidden network dependency for core dictation.
6. User controls history and audio retention.

### Security Requirements

1. Store history in an app-private local database.
2. Avoid storing raw audio by default.
3. Support delete all local data.
4. Avoid logging transcript content unless user enables diagnostic logging.
5. Make all network access explicit, such as model download checks.

## 20. Accessibility

The app should be usable by people who rely on dictation because typing is painful or impractical.

Requirements:

1. Keyboard-accessible settings and history.
2. VoiceOver labels for all controls.
3. Clear permission instructions.
4. Visual recording state.
5. Optional sound cues for start, stop, cancel, and inserted.
6. Optional larger overlay.
7. Reduced motion support.

## 21. MVP Scope

### MVP Must Have

1. macOS menu bar app.
2. Microphone recording.
3. Local model download and selection.
4. Local transcription.
5. Global configurable shortcut.
6. Hold-to-record.
7. Toggle recording.
8. Automatic paste into active app.
9. Clipboard fallback.
10. Permission onboarding.
11. Recording overlay.
12. At least three modes:
    - Plain Dictation.
    - Clean Dictation.
    - Coding Prompt.
13. Local transcript history.
14. Custom replacements.
15. Privacy settings.

### MVP Should Have

1. Mode cycling shortcut.
2. Per-app default mode.
3. Raw and final transcript view.
4. Audio input device selector.
5. Silence trimming.
6. Basic noise handling.
7. Model performance labels.

### MVP Can Defer

1. Local LLM cleanup.
2. Selected text transformation.
3. Clipboard context.
4. Deep links.
5. Raycast or Alfred integration.
6. Speaker separation.
7. Translation.
8. Real-time streaming transcript.
9. Team management.

## 22. Future Versions

Potential later additions:

1. Local LLM-powered rewrite modes.
2. User-installed local model support.
3. Real-time partial transcript display.
4. Selected-text commands.
5. App-aware automatic mode switching.
6. Deep links for automation.
7. Shortcuts.app actions.
8. Raycast and Alfred integrations.
9. Meeting transcription from system audio.
10. Speaker diarization with local models.
11. Optional cloud providers behind explicit opt-in.
12. Cross-device settings sync behind explicit opt-in.

## 23. Quality Bar

The product should be judged by whether users trust it as a daily input method.

Acceptance criteria:

1. A user can install the app, grant permissions, download a model, and complete first dictation in under 5 minutes.
2. A user can dictate into Apple Notes, Safari, Chrome, Slack, Messages, Mail, Cursor, VS Code, and Terminal.
3. A failed paste does not lose the transcript.
4. A user can change the main shortcut without restarting the app.
5. A user can use the app with network disabled after models are installed.
6. A user can delete all transcripts and local audio.
7. The app gives immediate visual feedback when recording starts.
8. The app does not require users to manually copy from the transcript window for normal dictation.

## 24. Research Notes on Superwhisper

Superwhisper's public positioning and documentation describe the following relevant behaviors:

1. It is a system-wide speech-to-text app where text appears wherever the cursor is.
2. It supports global shortcut or push-to-talk recording.
3. It can run on-device models so audio does not need to leave the computer.
4. It emphasizes cleaned-up text rather than raw transcripts.
5. It supports modes for different output styles such as messages, email, notes, and technical writing.
6. It supports keyboard-based mode switching, menu bar mode switching, auto-activation rules, and deep links.
7. Its advanced mode can use active app, selected text, and clipboard context to improve output.
8. It includes history and custom presets.

Sources reviewed:

1. Superwhisper speech-to-text product page: https://superwhisper.com/speech-to-text-app
2. Superwhisper mode switching documentation: https://superwhisper.mintlify.app/modes/switching-modes
3. Superwhisper Super Mode documentation: https://superwhisper.mintlify.dev/docs/modes/super
4. Superwhisper App Store listing: https://apps.apple.com/us/app/superwhisper-ai-dictation/id6471464415
