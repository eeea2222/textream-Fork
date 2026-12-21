# TextreamVoice library

Dictation, transcription and speaker labels for macOS apps. This page covers the Swift package. For the app, see the [app guide](voice-replacement.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img src="assets/flow-light.svg" alt="Audio goes to a speech model, then to speaker matching, and leaves as text" width="100%">
</picture>

**Contents**

- [Install](#install)
- [Permissions](#permissions)
- [Quick start](#quick-start)
- [Recipes](#recipes)
- [API reference](#api-reference)
- [Options](#options)
- [Output formats](#output-formats)
- [Command line](#command-line)
- [Errors](#errors)
- [Limits](#limits)

## Install

The package needs macOS 15 or later. Building it needs Swift 6.2 and the macOS 26 SDK. It does not support iOS.

```swift
dependencies: [
    .package(url: "https://github.com/eeea2222/textream-Fork.git", branch: "master"),
],
targets: [
    .executableTarget(name: "MyApp", dependencies: [
        .product(name: "TextreamVoice", package: "textream-Fork"),
        .product(name: "TextreamVoiceUI", package: "textream-Fork"),   // optional
    ]),
]
```

No tagged version contains this package yet. To keep your build stable, replace `branch: "master"` with `revision: "<commit>"`.

## Permissions

Add the Info.plist keys for the features you use:

| Feature | Requirement |
| --- | --- |
| Microphone | `NSMicrophoneUsageDescription` |
| Apple Speech (`automatic`, `classic`) | `NSSpeechRecognitionUsageDescription` |
| Computer audio | `NSAudioCaptureUsageDescription` |
| Typing in other apps | Accessibility access, and no App Sandbox |
| Hardened runtime with a microphone | `com.apple.security.device.audio-input` entitlement |

`requestPermissions()` asks for what the current options need. `requestAccessibility()` shows the separate Accessibility prompt.

## Quick start

`VoiceEngine` is the only object you need. It runs on the main actor, is `@Observable` and runs one session at a time.

```swift
import TextreamVoice

let voice = VoiceEngine()
voice.configuration.language = "en-US"

let transcript = try await voice.transcribe(audioFile)
print(transcript.text)
```

Options are saved at once and apply to the next session.

## Recipes

### Type in the focused app

```swift
voice.requestAccessibility()
if !voice.enableShortcut() {
    print("Another app uses this shortcut.")
}
```

The shortcut calls `toggle()`. Set `shortcutAction` to do something else, or call `start()` and `stop()` yourself.

### Receive live text

```swift
for try await update in voice.transcripts() {
    print(update.isFinal ? "Final:" : "Live:", update.text)
}
```

The loop ends after `voice.stop()`. Cancelling the task ends the session without a final transcript.

### Transcribe a meeting

```swift
voice.configuration.mode = .labeled
let meeting = try await voice.transcribe(audioFile)

for turn in meeting.turns {
    print(turn.start, turn.end, turn.label, turn.text)
}
if let reason = meeting.incompleteReason {
    print("Stopped early:", reason)
}
```

### Save a speaker

Record 5–10 seconds of one person talking clearly.

```swift
voice.enroll(.newProfile(name: "Efe"))
// Later, or wait 12 seconds for it to stop by itself:
voice.stop()
```

`status` then says whether the profile was saved. A profile holds up to four samples, one per input. Add a sample for each microphone the person uses:

```swift
if let profile = voice.profiles.first(where: { !$0.covers(voice.currentSource) }) {
    voice.enroll(.addSample(profile.id))
}
```

### Download an on-device model

```swift
await voice.models.refresh()
if voice.models.state(of: .dictation, language: "tr-TR") == .notInstalled {
    try await voice.models.install(.dictation, language: "tr-TR")
}
voice.configuration.speechModel = .dictation
voice.configuration.language = "tr-TR"
```

### Send a transcript to a language model

```swift
let messages = transcript.chatMessages       // role, name and content
let body = try JSONEncoder().encode(messages)
```

### Keep nothing on disk

```swift
let voice = VoiceEngine(storage: MemoryVoiceStorage())
```

`VoiceEngine()` keeps options and profiles in `UserDefaults`. Implement `VoiceStorage` to keep them somewhere else.

### Show the settings window

```swift
import TextreamVoiceUI

let interface = VoiceInterface(engine: voice)
interface.showSettings()   // or showIsland()
```

Keep a reference to `interface` for as long as the window is open.

## API reference

### VoiceEngine

| Member | Purpose |
| --- | --- |
| `init(storage:)` | Creates an engine. Uses `DefaultsVoiceStorage` by default. |
| `configuration`, `resetConfiguration()` | All [options](#options). Resetting keeps the profiles. |
| `start()`, `stop()`, `toggle()` | Dictate in the focused editor |
| `cancel()` | Ends the session at once. Text already typed stays. |
| `transcripts()` | Live text and one final transcript from the selected input |
| `transcripts(of:)` | The same for an audio file |
| `transcribe(_:)` | The final transcript of an audio file |
| `phase` | `ready`, `preparing`, `recording` or `processing` |
| `status`, `level`, `isEnrolling` | Short message, input level from 0 to 1, and whether a profile is being recorded |
| `enableShortcut()`, `disableShortcut()`, `shortcutReady`, `shortcutAction` | Global shortcut |
| `permissions`, `refresh()` | `accessibility`, `microphone` and `speechRecognition`, and how to read them again |
| `requestPermissions()`, `requestAccessibility()` | Ask the user |
| `microphones` | Inputs with `uid` and `name` |
| `models` | [Speech models](#speechmodellibrary) |
| `profiles`, `enroll(_:)`, `renameProfile(_:to:)`, `removeProfile(_:)` | [Speaker profiles](#voiceprofile) |
| `suggestedProfileName`, `currentSource` | First free "Speaker N" name, and the identifier of the selected input |
| `shutdown()` | Stops everything and releases the shortcut and system listeners |

### VoiceTranscript

| Member | Purpose |
| --- | --- |
| `text` | Text formatted with the current options |
| `turns` | Finished turns. Live updates can hold more text than their turns. |
| `isFinal` | True for the last update |
| `incompleteReason` | Why a final transcript ends too early. Nil when it is complete. |
| `json()`, `chatMessages` | [Output formats](#output-formats) |

### VoiceTurn

| Member | Purpose |
| --- | --- |
| `text` | What was said |
| `speakers` | `.profile(name)` or `.unprofiled(number)`. Empty when no voice clearly fits. Two entries, louder voice first, when two known voices talk at the same time. |
| `label` | Name for display, such as `Efe`, `unprofiled 1` or `Efe + unprofiled 1` |
| `speaker`, `unprofiledNumber` | Profile name or number of the louder voice |
| `isOverlapping` | True when two people talk at the same time |
| `start`, `end` | Seconds of audio since the session started |

Numbers stay with a voice during one session and start again in the next. They are not stored.

### SpeechModelLibrary

| Member | Purpose |
| --- | --- |
| `refresh()`, `isLoaded` | Read the models macOS offers now. Call it before the members below. |
| `models` | Models this macOS version offers |
| `languages(for:)` | Language identifiers such as `tr-TR` |
| `state(of:language:)` | `unsupported`, `notInstalled`, `downloading(progress)` or `installed` |
| `install(_:language:)` | Downloads a `dictation` or `transcriber` model from Apple |

| Model | Runs | Notes |
| --- | --- | --- |
| `automatic` | See the other rows | Apple Speech, or an installed on-device model when Apple Speech cannot run |
| `classic` | Apple's servers or this Mac | Set `onDeviceOnly` to keep audio on this Mac |
| `dictation` | This Mac, macOS 26 or later | One download per language |
| `transcriber` | This Mac, macOS 26 or later | Fewer languages. Always punctuates. |

### VoiceProfile

| Member | Purpose |
| --- | --- |
| `id`, `name`, `samples` | Identity and up to four voice samples |
| `covers(_:)` | Whether a sample fits an input, such as `currentSource` |
| `isOutdated` | True when every sample comes from an older, less accurate model. One new sample fixes it. |

Names must be unique and have at most 32 characters. Parentheses, colons, line breaks, ` + ` and names such as `unprofiled 1` are reserved for labels.

### VoiceStorage

A protocol with `loadConfiguration()`, `loadProfiles()` and a `save(_:)` for each. The package includes `DefaultsVoiceStorage` and `MemoryVoiceStorage`.

### VoiceInterface

Part of `TextreamVoiceUI`. `init(engine:)`, `showSettings()` and `showIsland()`.

## Options

Set these on `voice.configuration`, with `--set` or in a JSON file.

| Option | Default | Effect |
| --- | --- | --- |
| `audioSource` | `microphone` | `microphone` or `computerAudio` |
| `microphoneUID` | empty | CoreAudio device UID. Empty uses the system default. |
| `filterComputerPlayback` | false | Reduce this Mac's playback in the microphone |
| `speechModel` | `automatic` | `automatic`, `classic`, `dictation` or `transcriber` |
| `onDeviceOnly` | false | Keep Apple Speech on this Mac |
| `punctuation` | true | Automatic punctuation. `transcriber` always adds it. |
| `vocabulary` | empty | Names and terms separated by commas or lines, up to 100 |
| `languageMode` | `fixed` | `fixed` or `multilingual` |
| `language` | system | Language in fixed mode, such as `tr-TR` |
| `languages` | system | Up to three languages in multilingual mode |
| `mode` | `single` | One speaker, `labeled` turns or `plain` turns |
| `recognitionEnabled` | true | Match profiles, number other voices and split turns where the voice changes. Off bypasses profile filtering. |
| `labelsEnabled` | true | Prefix labeled turns with `(name):`, `(unprofiled 1):` or `(unprofiled):` |
| `includeUnprofiled` | true | Keep unmatched turns |
| `numberUnprofiled` | true | Give each voice without a profile its own number in `labeled` and `plain` mode. Needs `recognitionEnabled`. |
| `labelOverlaps` | true | Name both speakers when two known voices talk at the same time, in `labeled` and `plain` mode. Needs `recognitionEnabled`, and `numberUnprofiled` for voices without a profile. |
| `lineTemplate` | `({speaker}): {text}` | Labeled line, with `{speaker}`, `{text}`, `{start}` and `{end}`. `{text}` is required. |
| `matchThreshold` | 0.88 | Minimum speaker similarity, 0.80 to 0.97. Higher values accept fewer strangers. |
| `shortcut` | ⌃⌥D | `keyCode` and Carbon `modifiers` |
| `clickWindowMS` | 500 | Triple-click window of the island, 250 to 1200 ms |

`VoiceConfiguration` is `Codable`. Decoding keeps the default for missing or unknown values, and `merging(_:)` applies partial JSON to an existing configuration.

## Output formats

**Labeled text** uses `lineTemplate` for each turn. This is the start of a real transcript of synthetic voices:

```text
(unprofiled 1): Good morning everyone shall we start with a budget for next year?
(unprofiled 2): Yes, I have the numbers here we spent less than we planned in the spring
```

**JSON** from `json()` or `--json` keeps its fields within one `version`:

```json
{
  "text": "(unprofiled 1): Good morning everyone shall we start with a budget for next year?",
  "turns": [
    {
      "end": 4.08,
      "label": "unprofiled 1",
      "overlap": false,
      "speakers": [{ "kind": "unprofiled", "number": 1 }],
      "start": 0,
      "text": "Good morning everyone shall we start with a budget for next year?"
    }
  ],
  "version": 1
}
```

A profile appears as `{ "kind": "profile", "name": "Efe" }`. `incompleteReason` is present only when the transcript is incomplete.

**Chat messages** from `chatMessages` or `--chat` join neighboring turns of one speaker. Every message has the role `user`:

```json
[
  {
    "content": "Good morning everyone shall we start with a budget for next year?",
    "name": "unprofiled 1",
    "role": "user"
  }
]
```

Some model APIs limit the characters in `name`, so check that spaces and `+` are allowed.

## Command line

`textream-voice` has no interface by default. Without a command it waits for the shortcut and types in the focused editor.

```sh
swift run textream-voice -UI
swift run textream-voice --dictate --set language=en-US
swift run textream-voice --file meeting.m4a --set mode=labeled --json
swift run textream-voice --file meeting.m4a --set mode=labeled --chat
swift run textream-voice --config options.json --save
swift run textream-voice --install dictation:tr-TR
```

`--help` lists every command. `--set` and `--config` accept the options above and last for one run unless you add `--save`. Options changed in the settings window are always saved. `--set shortcut=null` restores the default shortcut. The text goes to standard output and messages to standard error. An incomplete transcript is printed and the exit status is 1.

macOS gives a command line tool the permissions of the terminal that starts it, and Apple Speech cannot ask for permission there. `automatic` then uses an installed on-device model. The tool and the app keep separate settings. **Textream Voice.app** contains the same program and opens the interface because its Info.plist sets `TextreamVoiceUI`.

## Errors

`transcribe(_:)` and the streams throw when a session cannot start or has no usable text. The error's `localizedDescription` is a short message for the user, such as "Another session is running." `cancel()` throws `CancellationError`.

A failure after the first words does not throw. The final transcript then keeps the text up to that point and sets `incompleteReason`. A failed speech request is repeated with the same audio before the session gives up.

`start()` and `enroll(_:)` do not throw. Read `status` for their result.

## Limits

- Similar voices can share a number, and one person can get two. Short or noisy turns can stay `unprofiled`.
- In simulated overlaps about 30% of the words were marked. Speech recognition returns one text for mixed audio, so words of the quieter person can be missing.
- Accuracy was measured with 22 macOS voices and simulated microphones. Rates for real people will differ.
- The models do not detect a language switch inside a sentence without a pause.
