# gh-accept-invite

A [GitHub CLI](https://cli.github.com) extension for triaging repository invitations in bulk.

GitHub's web UI accepts invitations one at a time, behind email links and sudo-mode
prompts. That falls apart the moment an org invites you to seventy repos at once. The
REST API exposes the whole pending queue at `/user/repository_invitations`, so this
filters that queue and acts on the entire selection in one pass.

## Install

```sh
gh extension install jon-the-dev/gh-accept-invite
```

## Usage

```sh
gh accept-invite                              # list everything pending
gh accept-invite list --owner acme-corp       # list one org's invitations
gh accept-invite accept --match 011           # accept a subset
gh accept-invite accept --all --dry-run       # preview the full sweep
gh accept-invite decline --match 'sandbox'    # decline the noise
```

`list` is the default command, so a bare `gh accept-invite` shows the queue:

```
  REPOSITORY                       ACCESS  VIS      INVITED BY        SINCE
  acme-corp/widget-api             write   private  someone           2026-08-20
  acme-corp/widget-web             write   private  someone           2026-08-20
  acme-corp/legacy-scratch         read    private  someone           2026-08-14  (expired)

    3 pending invitation(s).
```

### Selection

| Flag | Effect |
| --- | --- |
| `--match TERMS` | Fuzzy match against `owner/repo`. |
| `--owner LOGIN` | Keep invitations from this owner (case-insensitive exact match). |

Matching is case-insensitive and ignores separators on both sides, so any of
`potion-voice`, `potionvoice`, or `POTION_VOICE` select the same repo. Whitespace
splits the query into terms that must *all* match, in any order:

```sh
gh accept-invite list --match 011              # every repo with 011 in the name
gh accept-invite list --match 'potion voice'   # acme/voice-potion-api matches too
```

This is deliberately not regex. Repository names are full of hyphens and dots, which
are regex metacharacters, so anything useful needed escaping — `'\-011\-'` to select
a batch.
| `--all` | Act on every pending invitation. |

`accept` and `decline` refuse to run without one of the three, so a mistyped command
can't sweep the queue. Both print the selection and prompt before writing anything.

### Options

| Flag | Effect |
| --- | --- |
| `-n`, `--dry-run` | Print the plan, make no API calls. |
| `-y`, `--yes` | Skip the confirmation prompt. |
| `-h`, `--help` | Full help. |
| `-V`, `--version` | Print the extension version. |

Without a TTY on stdin there is nobody to prompt, so `accept` and `decline` refuse to
act unless `--yes` is explicit. Piping into the command does **not** count as consent:

```sh
echo n | gh accept-invite accept --all      # refuses, exits 1
gh accept-invite accept --all --yes         # acts
```

## Behaviour worth knowing

- **Invitations expire after 7 days.** Expired ones are marked in the listing and
  skipped by `accept` and `decline`, since the API rejects them.
- **The queue is read once**, up front, and every subsequent action uses that
  snapshot — the ids acted on are exactly the ones you were shown.
- **Declining is permanent.** The inviter has to send a new invitation.
- Exit status is non-zero if any individual accept or decline failed; the failing
  repo and the API's error are printed inline.
- **Three consecutive failures stop the run.** A systemic problem — a credential the
  org rejects, a revoked scope, a rate limit — fails on every invitation, and
  replaying the same 403 once per repo buries the one line that matters.

## Troubleshooting

### Check the web UI when the error explains nothing

The API is not always candid about *why* an invitation won't accept. Org-level
policies — enforced two-factor auth is the usual one — can block acceptance while the
API returns a bare error that never names the policy. The web interface does name it.

So if a run fails and the message doesn't tell you what to change, open the
invitation at `https://github.com/<owner>` in a browser and read the banner there
before debugging anything locally. If the browser accepts an invitation the CLI
can't, the difference is your credential or an org policy, not this extension.

### Every accept returns 403

`gh` prefers `$GITHUB_TOKEN` over the credential from `gh auth login`. If that env var
holds a classic PAT, an enterprise policy can reject it for every request while the
same accept works fine in the browser:

```
The '<Company> - Enterprise' enterprise forbids access via a personal access tokens
(classic) if the token's lifetime is greater than 366 days. (HTTP 403)
```

`gh auth login` issues an OAuth token (`gho_`), which is a different credential type
and not subject to classic-PAT policies. If you have both, retry with the env var out
of the way for just this command:

```sh
env -u GITHUB_TOKEN gh accept-invite accept --all
```

Keep the `unset` scoped to the invocation rather than your shell profile — whatever
set `$GITHUB_TOKEN` probably needs scopes the OAuth token doesn't carry.

## Requirements

`gh`, authenticated with a token carrying the `repo` scope. No `jq` binary, no
coreutils — JSON is reduced to TSV by gh's built-in `--jq` and filtered with `awk`.
The script targets macOS system bash 3.2, so it also runs anywhere newer.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

AGPL-3.0. See [LICENSE](LICENSE).
