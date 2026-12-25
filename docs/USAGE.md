# Using Solvor

Connecting to a Keep host, and removing Solvor.

[Back to the README](../README.md)

## Usage

You need a Keep host ([zyvorai/fabric](https://github.com/zyvorai/fabric), on a Linux machine with FluxVM) and a scoped **user token**
(`POST /v1/user-tokens`, scopes `read run approve`), not the operator token.

Open **Settings**, enter the host (for example `http://127.0.0.1:9096` through `ssh -L 9096:127.0.0.1:9096 you@host`), your token and user
id, and connect. Then drop a file on the window and pick a use case.

## Uninstall

1. In **Settings**, turn **Open at login** off and press **Forget the token** (shown while connected).
2. Quit Solvor and delete it from Applications.
3. Delete its data: `rm -rf ~/Library/Application\ Support/Solvor ~/Library/Caches/dev.zyvor.solvor ~/Library/HTTPStorages/dev.zyvor.solvor ~/Library/WebKit/dev.zyvor.solvor` and `defaults delete dev.zyvor.solvor`.
4. Remove what is left in the Keychain: `security delete-generic-password -s dev.zyvor.keep.token` (only if you skipped step 1) and, if you ever opened **Approvals**, `security delete-generic-password -s dev.zyvor.keep.approval-key`.

Reports saved next to watched files (`name.keep.md`) are yours and are left in place.

