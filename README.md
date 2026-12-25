<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/solvor-banner-dark.png">
  <img src="docs/social/solvor-banner-light.png" width="840" alt="Solvor: drop a file, get answers.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/solvor?label=release&color=0071e3)](https://github.com/zyvorai/solvor/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvor.dev/solvor)

</div>

<img alt="Solvor on its use-case screen: a drop area and cards for contract clauses, CSV cleanup, log triage and mailbox triage." src="docs/images/solvor-home.png" width="840">

Solvor sends a file to a **Merion host you run**. The host boots a throw-away microVM with no network, reads the file there with a fixed extractor (no model is involved unless a use case says so and your host allows it), returns the summary and throws the cell away. Solvor shows the result and what the cell did.

## Quickstart

You need macOS 26 or later, and a Merion host ([zyvorai/fabric](https://github.com/zyvorai/fabric), on a Linux machine with FluxVM).

1. Download the DMG and its `.sha256` file from the [releases page](https://github.com/zyvorai/solvor/releases) into one folder and check it: `shasum -a 256 -c Solvor-*.dmg.sha256`.
2. Open the DMG, drag **Solvor** to Applications and open it.
3. In **Settings**, enter the host, a scoped user token and your user id, then drop a file on the window. [Token scopes and SSH tunnel](docs/USAGE.md#usage)

## What you get

| Feature | What it does |
|---|---|
| **Drop anything** | Drag a file on the window, a card, the menu bar or Finder's Services menu. Solvor suggests a use case from the file type; several files run as a batch, one cell each. |
| **Use cases from your host** | Documents, phone exports, Mac and Windows reports, developer tools, browser exports and office sheets. Your own packs appear too. |
| **Read an email from your browser** | Reads the front tab of Safari, Chrome, Brave, Edge or Arc on your click. You review the text first, and redaction hides one-time codes, long account numbers and tracking parameters. |
| **Talk to it** | Speech is transcribed and translated to English on your Mac, a fixed set of commands is recognised, and Solvor asks before it acts. |
| **Watch folders** | A rule runs each new file once and can save `name.keep.md` next to it. |
| **Approve with Touch ID** | Approvals are signed in the Secure Enclave over the exact text the host checks. Voice, Siri and Shortcuts can never approve or deny. |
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
  A[Your Mac<br/>Solvor] -- file + user token --> B[Your Merion host]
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

## Status

Verified against a real Merion host with real cells: connecting and listing, running files, batches, the watched-folder flow end to end, the
email pipeline (page text to `.eml` to a use case), and approval signing against the runtime's own test vectors.

Not yet verified, because each needs a permission or hardware: reading a real logged-in webmail page (needs
macOS Automation permission and the browser's "Allow JavaScript from Apple Events"), Siri and Shortcuts registration, the microphone,
Speech and Translation, the Services entry, the `keep://` URL scheme, and approving a waiting request.

Not included: an App Store build, a push relay (approvals are polled every 20 s while the app runs), a Share-sheet extension, and Firefox email reading (Firefox has no scripting interface).

## Documentation

| Topic | Pages |
|---|---|
| Setup, token scopes and uninstall | [Using Solvor](docs/USAGE.md) |
| Merion host | [zyvorai/fabric](https://github.com/zyvorai/fabric) |

## Support

Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License

**Free, with no order** ([Solvor Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

[Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`; see [NOTICE](NOTICE)). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed.

**Price:** INR 3,999 per Mac per year incl. 18% GST in India; US$40 per Mac per year excl. tax elsewhere. Buy: [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo.
