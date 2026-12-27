<!-- SPDX-FileCopyrightText: 2026 Andrii Co. -->
<!-- SPDX-License-Identifier: PolyForm-Small-Business-1.0.0 -->
# Check Rattle scripts

Checks and builds every [rattle-script](https://segments.rs) file in a repository, and runs none of them. An error shows
on its line of the pull request.

```yaml
permissions:
  contents: read
jobs:
  scripts:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: segments-rs/setup-rattle@v1
        with:
          profile: script
      - uses: segments-rs/check-rattle-scripts@v1
```

Each script is checked as `rattle-script --check` does it: its text follows the rules, its segments match their locked
hashes, and it compiles. With `proved: true` its proofs are checked too, and with `require-signature: true` its
signature.

## Inputs

| Name | Default | |
|---|---|---|
| `files` | every tracked file with `rattle-script` in its `#!` line, or a rattle-script header | git pathspecs separated by spaces, such as `tools/*.rt :!tools/old` |
| `proved` | `false` | Prove every script. Needs `setup-rattle` with `profile: proofs`. |
| `require-signature` | `false` | Refuse a script that isn't signed by a trusted key |
| `paranoid` | `false` | Hash each cached build again, as `rattle-script --paranoid` does, and build it afresh if it isn't what was built |
| `trust-keys` | | Fingerprints of the keys to trust, besides segments.rs's own, one per line, or `any` (see below) |
| `key-files` | | Key files in the repository, one per line, binary or ASCII-armored |
| `key-text` | | ASCII-armored public keys, such as a repository variable's value |
| `key-urls` | | `https://` addresses of key files, one per line |
| `key-emails` | | Email addresses, one per line, looked up in their domain's Web Key Directory |
| `key-github-users` | | GitHub accounts, one per line, whose registered GPG keys to take |
| `key-dns` | | Email addresses, one per line, looked up as `OPENPGPKEY` records (RFC 7929) that a resolver validated with DNSSEC |
| `key-servers` | | `https://` keyservers, one per line, asked for the fingerprints in `trust-keys` |
| `trust` | | The earlier name of `key-files`, its names separated by spaces or lines |
| `cache` | `true` | Keep the builds, the segments and the keys from keyservers in GitHub's cache |

## Whose signatures count

Every key has to be a NIST P-384 OpenPGP key with a signing subkey, as rattle-script's own verifier wants it, and
`rattle-script trust import` checks its binding signatures before the key is trusted. Where the keys come from:

| `trust-keys` | Files and text | URLs, Web Key Directory, GitHub, DNS | Keyservers |
|---|---|---|---|
| fingerprints | only the keys with those fingerprints, every copy of each | the same | asked for each fingerprint not found so far; the key they give has to have it |
| `any` | every key they give | every key they give | refused: anyone can put a key on a keyserver |
| empty | every key they give | refused: say `any` to let the server choose | refused |

Whoever runs a server on the network would choose the keys, so those sources take part only when `trust-keys` names
the keys or says `any` out loud. A key file with several keys (a key ring) is taken key by key: one that rattle-script
can't use, such as an Ed25519 or an RSA key, is skipped with a line in the log, and the check stops only if a key that
`trust-keys` names can't be used.

With fingerprints, every source is only a place to fetch from: a key that doesn't have the fingerprint isn't used, so
the server, the mirror or anyone between them can't swap it. A short key ID (8 or 16 hex digits) is refused, since a
key made for one matches it in minutes. Without fingerprints, each source is the identity you chose to trust: the
repository (key files: protect them with a code owner's review), whoever can change the repository variable (key text),
the domain's owner (URLs, the Web Key Directory, DNS), or the GitHub account's owner. The Web Key Directory and DNS
take only keys with a user ID of the address asked for.

```yaml
- uses: segments-rs/check-rattle-scripts@v1
  with:
    require-signature: true
    trust-keys: |
      E9544B154F39D88C08FA56B2A0414659C0DE5EA1
    key-servers: https://keys.openpgp.org
```

Network sources use `https://` only, with curl. Keyservers are asked each time; a key that one gave, and that
rattle-script took, is kept in GitHub's cache under its fingerprint (with `cache: true`), and that copy is used only
when no keyserver can be reached. keys.openpgp.org gives a key without its user IDs until their address is verified
there, and rattle-script can't take such a key: the log says so, and the next keyserver is asked. Each lookup tries
once more after a failure, and names this action, and nothing about the repository, as its User-Agent. A source that
can't be reached fails the job rather than leaving the check out. `OPENPGPKEY` records are taken from Cloudflare's
DNS-over-HTTPS resolver, and only when it says DNSSEC validated them.

What reads the keys is rattle-script's own proved code, from Rattle 2026.12.26 on: armor, key rings, fingerprints, user
IDs and every binding signature. With an older release, only `key-files` (and `trust`) with binary keys work, as in
1.0, and the other key inputs stop with a message. Each check has a trust store of its own, so the keys it takes aren't
trusted by later steps of the job.

Builds come from GitHub's cache when the script, its segments and the compiler haven't changed. Whoever can write to the
cache of your default branch can change them there. `paranoid: true` doesn't stop that, since the record of each build's
hash comes from the same cache: it catches a build damaged there. To build everything anew, set `cache: false`.

## Outputs

`checked` counts the scripts, and `failed` lists those that failed, one to a line.

## License and help

The [PolyForm Small Business License 1.0.0](LICENSE): free for small companies as it defines them. A larger company needs a
commercial license, from [license@andrii.net](mailto:license@andrii.net). This is source-available, not open source.

- A bug: open an issue here. [Getting help](https://github.com/segments-rs/.github/blob/main/SUPPORT.md) has the rest.
- A security problem: report it privately, as the
  [security policy](https://github.com/segments-rs/.github/blob/main/SECURITY.md) says.
