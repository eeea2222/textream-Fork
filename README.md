<div align="center">

<img src="docs/assets/hero.svg" alt="Textream Voice: dictation for macOS that labels each speaker" width="100%">

<p>
<img src="https://img.shields.io/badge/macOS-15%2B-0d9488" alt="macOS 15 or later">
<img src="https://img.shields.io/badge/Swift-6.2%2B-0d9488" alt="Swift 6.2 or later">
<img src="https://img.shields.io/badge/SwiftPM-library-0d9488" alt="Swift package">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0d9488" alt="MIT license"></a>
</p>

<p><b><a href="#install-the-app">Install the app</a></b> · <b><a href="#use-the-library">Use the library</a></b> · <b><a href="#command-line">Command line</a></b> · <b><a href="docs/voice-library.md">Library documentation</a></b> · <b><a href="docs/voice-replacement.md">App guide</a></b></p>

</div>

Textream Voice turns speech into text in the app you are already using. Press **Control–Option–D**, speak, and press it again. It can also write down who said what, from a microphone, from audio playing on the Mac or from a file.

The same code is a Swift package, so you can add dictation and speaker labels to your own macOS app.

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Types where your cursor is</h3>
      Inserts live text at the cursor or replaces the selection. It never uses the clipboard and never presses Return.
    </td>
    <td width="50%" valign="top">
      <h3>Labels speakers</h3>
      Matches saved voice profiles and gives everyone else a steady number, such as <code>unprofiled 1</code>. Matching runs on your Mac.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Offers several speech models</h3>
      Uses Apple Speech, or Apple's on-device models on macOS 26 or later. Follows up to three languages in one dictation.
    </td>
    <td valign="top">
      <h3>Gives you structured output</h3>
      Returns plain text, your own line template, versioned JSON with times, or chat messages for a language model.
    </td>
  </tr>
</table>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
  <img src="docs/assets/flow-light.svg" alt="Audio goes to a speech model, then to speaker matching, and leaves as text" width="100%">
</picture>

## Install the app

You need macOS 15 or later and Swift 6.2 Command Line Tools with the macOS 26 SDK or newer.

```sh
git clone https://github.com/eeea2222/textream-Fork.git
cd textream-Fork
Textream/build-voice.sh
open "Textream/build/Textream Voice.app"
```

Then allow these for **Textream Voice**:

| Permission | Why |
| --- | --- |
| Microphone | To hear you |
| Speech Recognition | For Apple Speech. The on-device models work without it. |
| Accessibility | To type in other apps |

Triple-click the island to open Settings. The [app guide](docs/voice-replacement.md) covers setup, privacy, languages and voice profiles.

## Use the library

Add the package to `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/eeea2222/textream-Fork.git", branch: "master"),
],
targets: [
    .executableTarget(name: "MyApp", dependencies: [
        .product(name: "TextreamVoice", package: "textream-Fork"),
    ]),
]
```

Transcribe a recording with speaker labels:

```swift
import TextreamVoice

let voice = VoiceEngine()
voice.configuration.mode = .labeled
voice.configuration.language = "en-US"

let transcript = try await voice.transcribe(audioFile)
for turn in transcript.turns {
    print(turn.start, turn.label, turn.text)
}
```

| Product | Contents |
| --- | --- |
| `TextreamVoice` | Every feature and option, without an interface |
| `TextreamVoiceUI` | Optional settings window and island |
| `textream-voice` | Command line tool, headless unless you pass `-UI` |

The [library documentation](docs/voice-library.md) has recipes, the API reference, all options and the output formats.

## Command line

```sh
swift run textream-voice                                        # shortcut dictation, no window
swift run textream-voice -UI                                    # with settings window and island
swift run textream-voice --file meeting.m4a --set mode=labeled  # labeled transcript
swift run textream-voice --file meeting.m4a --set mode=labeled --json
```

`--help` lists every command.

## Good to know

- **Speaker labels can be wrong.** Similar voices, short turns and noise are hard to tell apart. Accuracy was measured with synthetic voices, so expect other rates with real people.
- **Most overlapping speech is not marked.** Tests with simulated overlaps marked about 30% of the overlapping words. Apple's models return one text for mixed audio, so words can be missing.
- **Apple Speech can send audio to Apple.** Turn on **On-device only** or choose an on-device model to keep audio on your Mac.

<details>
<summary><b>Development</b></summary>

<br>

| Path | Contents |
| --- | --- |
| `Textream/Textream/VoiceReplacement/core` | Options, profiles, output formats and storage |
| `Textream/Textream/VoiceReplacement/audio` | Microphone, computer audio and file input |
| `Textream/Textream/VoiceReplacement/recognition` | Speech models and speaker matching |
| `Textream/Textream/VoiceReplacement/integration` | Text fields of other apps and the global shortcut |
| `Textream/Textream/VoiceReplacement/session` | `VoiceEngine` |
| `Textream/Textream/VoiceReplacement/ui`, `app` | Settings window, island and command line |

```sh
Tests/run-voice.sh             # all checks, or one of: check, package, app
Tests/run-speaker-accuracy.sh  # speaker accuracy with macOS voices
```

The macOS app target and the package compile the same folders. The iOS target and the original teleprompter sources are unchanged and are not part of the macOS build.

</details>

## License and credits

Textream Voice is open source under the [MIT license](LICENSE). You can use, change and share it, also commercially, as long as you keep the copyright and license notice.

- Original [Textream](https://github.com/f/textream): copyright © 2026 Fatih Kadir Akın
- Textream Voice changes in this fork: copyright © 2026 EFE AYDIN
