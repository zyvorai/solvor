<p align="center">
  <img src="docs/images/solvor-icon.png" width="128" alt="Solvor">
</p>

<h1 align="center">Solvor</h1>

<p align="center">
  <b>Drop a file. Get answers. Nothing leaves the cell.</b><br>
  A native Mac app for <a href="https://github.com/zyvorai/fabric">Keep</a>: every file is read inside a sealed cell that has no network,<br>
  and every result shows the proof, the number of outbound connections the cell made.
</p>

<p align="center">
  <a href="https://github.com/zyvorai/solvor/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/zyvorai/solvor/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="macOS 26" src="https://img.shields.io/badge/macOS-26-blue">
  <img alt="Swift 5.10" src="https://img.shields.io/badge/Swift-5.10-orange">
  <img alt="Licence Zyvor Production 2.0" src="https://img.shields.io/badge/Licence-Zyvor_Production_2.0-1d1d1f">
</p>

<p align="center">
  <img src="docs/images/solvor-home.png" width="860" alt="Solvor: drop a file, pick a use case">
</p>

## Why

Statements, chat exports, contracts, logs, decks, receipts: the files people most want summarised are the ones they least
want to upload to a service that keeps them. Solvor sends the file to a **Keep host you run**. The host boots a throw-away
microVM with no network, reads the file there with a fixed extractor (no model is involved unless a use case says so and your
host allows it), returns the summary, and throws the cell away. Solvor shows the result and what the cell did.

## What you can do

| | |
|---|---|
| **Drop anything** | Drag a file on the window (or a card, the menu bar, Finder's Services menu). Solvor suggests the use case from the file type; several files run as one batch, one cell each. |
| **60+ use cases** | Documents, phone exports, Mac and Windows reports, developer tools, browser exports and office sheets. The list comes from your host, so your own packs appear too. |
| **Read an email from your browser** | One click reads the front tab of Safari, Chrome, Brave, Edge or Arc. You review and edit the text, redaction hides one-time codes, long account numbers and tracking parameters, and Solvor suggests the matching use case. |
| **Talk to it** | Speak in your language; Speech transcribes, Apple's on-device Translation makes English, a fixed set of commands is recognised, and Solvor asks before it acts. Siri and Shortcuts can start the same actions. |
| **Watch folders** | A rule (folder, patterns, use case) runs each new file once and can save `name.keep.md` next to it. |
| **Approve with Touch ID** | Approvals are signed in the Secure Enclave over the exact text the host will check. Voice, Siri and Shortcuts can never approve or deny. |
| **History** | Every run is kept; open one, or compare two. |

<table>
  <tr>
    <td><img src="docs/images/solvor-email.png" alt="Read an email from the browser"></td>
    <td><img src="docs/images/solvor-voice.png" alt="Talk to Solvor"></td>
    <td><img src="docs/images/solvor-result.png" alt="A result with the proof"></td>
  </tr>
  <tr>
    <td align="center">Read a browser email, with a redaction preview</td>
    <td align="center">Talk to Solvor</td>
    <td align="center">The proof on every result</td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  A[Your Mac<br/>Solvor] -- file + user token --> B[Your Keep host]
  B -- boots --> C[[Sealed cell<br/>no network]]
  C -- summary + 0 outbound connections --> B
  B -- result + proof --> A
  A -- Touch ID signature --> B
```

- The token lives in the macOS **Keychain** (this device only) and is sent only in the `Authorization` header.
- Before an upload Solvor scans the name and the first 512 KB for private keys, cloud and token strings and `.env`-style files,
  and asks first. It never echoes a secret.
- Email and voice are **user-triggered only**. Nothing is read in the background, nothing is sent to the mail site, and Solvor never
  sends, replies, deletes or clicks anything.
- **Be precise about the guarantee.** The evidence class is `software-test`: the cell has no network, and the result reports 0
  outbound connections, but whoever operates the host could still read a cell's memory. Solvor says so in Settings and on every result.

## Install

Needs **macOS 26** or newer.

1. Download `Solvor-<version>.dmg` and its `.sha256` file from the [releases page](https://github.com/zyvorai/solvor/releases) into one folder and check it: `shasum -a 256 -c Solvor-*.dmg.sha256`.
2. Open the `.dmg` and drag **Solvor** to **Applications**, then open it.

To upgrade, quit Solvor and replace the app in Applications.

## Uninstall

1. In **Settings**, turn **Open at login** off and press **Forget the token** (shown while connected).
2. Quit Solvor and delete it from Applications.
3. Delete its data: `rm -rf ~/Library/Application\ Support/Solvor ~/Library/Caches/dev.zyvor.solvor ~/Library/HTTPStorages/dev.zyvor.solvor ~/Library/WebKit/dev.zyvor.solvor` and `defaults delete dev.zyvor.solvor`.
4. Remove what is left in the Keychain: `security delete-generic-password -s dev.zyvor.keep.token` (only if you skipped step 1) and, if you ever opened **Approvals**, `security delete-generic-password -s dev.zyvor.keep.approval-key`.

Reports saved next to watched files (`name.keep.md`) are yours and are left in place.

## Quick start

You need a Keep host ([zyvorai/fabric](https://github.com/zyvorai/fabric), on a Linux machine with FluxVM) and a scoped **user token**
(`POST /v1/user-tokens`, scopes `read run approve`), not the operator token. Solvor needs **macOS 26** (Tahoe) and Xcode 26 to build: it is built on the Liquid Glass styles.

```bash
make run                       # builds and opens Solvor (ad-hoc signed, runs on the Mac that built it)
brew install xcodegen          # only if you change project.yml, then: make project
```

Open **Settings**, enter the host (for example `http://127.0.0.1:9096` through `ssh -L 9096:127.0.0.1:9096 you@host`), your token and user
id, and connect. For a debug login without the Keychain prompt:

```bash
make run KEEP_HOST=http://127.0.0.1:9096 KEEP_TOKEN=kut1.…   # debug builds only; release builds ignore these
```

`make help` lists the rest: `test`, `test-kit`, `test-app`, `project`, `catalog`, `icon`, `stop`, `clean`.

## Layout

```
Sources/KeepKit/     the client library, no UI: API client, Keychain token store, Secure Enclave approval signing,
                     secret scan, folder rules, email builder / redactor / router, voice command parser, pack catalogue
Sources/Solvor/      the SwiftUI app
Tests/               KeepKit unit tests (live tests run only with KEEP_API and KEEP_TOKEN) and app tests
tools/               icon generator, pack catalogue generator
project.yml          XcodeGen spec; Solvor.xcodeproj is generated from it and committed
```

Liquid Glass throughout (cards, buttons, sidebar) in the system accent colour. The only orange is the Zyvor mark.

## Honest status

Verified against a real Keep host with real cells: connecting and listing, running files, batches, the watched-folder flow end to end, the
email pipeline (page text to `.eml` to a use case), and approval signing against the runtime's own test vectors.

Built but **not verified** here, because each needs your permission or your hardware (a step-by-step checklist is in [docs/VERIFY.md](docs/VERIFY.md)): reading a real logged-in webmail page (needs
macOS Automation permission and the browser's "Allow JavaScript from Apple Events"), Siri and Shortcuts registration, the microphone,
Speech and Translation, the Services entry, the `keep://` URL scheme, and approving a waiting request.

Not included: an App Store build (builds from source are ad-hoc signed and run on the Mac that built them), a push relay (approvals are
polled every 20 s while the app runs), a Share-sheet extension, and Firefox email reading (Firefox has no scripting interface).

## Where this lives

This repository is a **snapshot** of [`integrations/macos-keep`](https://github.com/zyvorai/fabric/tree/main/integrations/macos-keep) in
[zyvorai/fabric](https://github.com/zyvorai/fabric), which is the source of truth for Solvor, the Keep runtime, the API and the packs.
Design notes and the API mapping: [docs/keep/MACOS-APP.md](https://github.com/zyvorai/fabric/blob/main/docs/keep/MACOS-APP.md).
Please open issues and pull requests there.

## Support

A 30-day trial is available on request from sales@zyvor.dev (a paid evaluation Order at no charge); production and any other use needs a paid Order under the Zyvor Production Licence v2.0. If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License

[Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`; see [NOTICE](NOTICE)). A 30-day trial is available on request from sales@zyvor.dev (a paid evaluation Order at no charge); production and any other use needs a paid Order under the Zyvor Production Licence v2.0.

**Price:** INR 3,999 per Mac per year incl. 18% GST in India; US$40 per Mac per year excl. tax elsewhere. Buy: [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo.
