# hermes-antigravity-oauth

[![CI](https://github.com/abacusbtc/hermes-antigravity-oauth/actions/workflows/ci.yml/badge.svg)](https://github.com/abacusbtc/hermes-antigravity-oauth/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/abacusbtc/hermes-antigravity-oauth)](LICENSE)

Run [Hermes Agent](https://hermes-agent.nousresearch.com) on your Google Antigravity plan. One sign-in, no API key.

> **Disclaimer.** This is an unofficial fork, **provided as-is and not maintained**: expect no support, fixes or updates. It is not affiliated with or endorsed by Nous Research or Google.
> **It has not been systematically tested against recent Hermes Agent releases.** Hermes ships often and has changed its plugin API several times, so a new Hermes release can break this plugin without warning. The only combination verified for this fork is the one in [Compatibility](#compatibility); treat every other Hermes, `agy`, OS or account type as untested. The plugin drives Google's `agy` CLI, whose behaviour Google can change at any time. Use it at your own risk, with the MIT licence's no-warranty terms.

## Fork notice

This is a one-off fork of [neerazz/hermes-antigravity-oauth](https://github.com/neerazz/hermes-antigravity-oauth) (MIT, © Neeraj Kumar Singh Beshane), which itself builds on [soyelmismo/hermes-antigravity-subscription](https://github.com/soyelmismo/hermes-antigravity-subscription) (MIT). It does not track upstream; for ongoing development, use the upstream project. It differs from upstream, as of December 2026, in three ways:

- It is installed from this Git repository. **It is not published to npm or GitHub Packages**; the `hermes-antigravity-oauth` package on npm is the upstream project, not this fork.
- `ANTIGRAVITY_WORKSPACE_RULES` defaults to **off**. A workspace `GEMINI.md` that carries the Hermes persona made Google reject every request with `RESOURCE_EXHAUSTED (429)` on agy 1.6.4 ([evidence](docs/compatibility.md#workspace-rules-and-the-429)).
- It labels quota, auth and native-tool errors as non-retryable for Hermes. Hermes decides what to do with that label: `v1.1.0` was still seen retrying a 429 once labelled.

## Quick start

You need Hermes Agent 0.21.0 or newer, Node 18+ for the installer, and the Antigravity CLI (`agy`) from <https://antigravity.google/cli>.

```bash
npx github:abacusbtc/hermes-antigravity-oauth     # install the plugin, enable it, sign in
agy models                                        # list the exact model IDs your plan allows
hermes --provider antigravity-oauth -m '<exact-model-id>'
```

Without Node: `hermes plugins install https://github.com/abacusbtc/hermes-antigravity-oauth --enable`, then `hermes auth add antigravity-oauth`.

If Hermes says `Hermes isn't configured yet`, make the plugin your default first:

```bash
hermes config set model.provider antigravity-oauth
hermes config set model.default '<exact-model-id>'
```

Model IDs are passed to `agy` verbatim, so use IDs exactly as `agy models` prints them (for example `gemini-4-hydrogen-medium`). The plugin keeps no model list of its own.

## Let your AI agent set it up

Paste this into an agent with a terminal:

```text
Set up the hermes-antigravity-oauth plugin so Hermes Agent on this machine runs on my Google Antigravity plan.
Fetch https://raw.githubusercontent.com/abacusbtc/hermes-antigravity-oauth/main/AGENT_SETUP.md and follow it step by step.
Run every check it lists, stop and ask me at each ASK or HUMAN step, never read or print my agy token,
and finish with the setup report at the end of that file.
```

[AGENT_SETUP.md](AGENT_SETUP.md) covers sign-in, remote code handoff, a test message and troubleshooting.

## How it works

Hermes runs the agent loop. The Python plugin adapts model calls to Google's official `agy` subprocess, which owns sign-in and every Google network request. SOUL and system instructions are sent inline in the prompt (or, with `ANTIGRAVITY_WORKSPACE_RULES=1`, through a workspace `GEMINI.md`).

The private HOME isolates workspace and session state, **not credentials or OS access**. The plugin can link or copy the encrypted token file and links the real macOS Keychains directory. It does not decrypt or parse token contents. Supported native tool events become offered Hermes tool calls under Hermes approvals; this is not a universal native-tool sandbox.

- [Architecture and source map](docs/architecture.md): runtime boundaries.
- [Internals](docs/internals.md): exact model IDs, context limits, optional live reasoning.
- [Compatibility](docs/compatibility.md): what was verified, how, and how to re-verify a new Hermes release.
- [Security policy](SECURITY.md): credential handling and reporting.

`/usage` and `hermes usage` report agy's model-group quota without a model turn.

## Compatibility

Last verified **2026-12-25**. Everything not listed here is untested.

| Component | Verified | Not verified |
|---|---|---|
| Hermes Agent | `v1.1.0` (commit `064c0c9`) | every other release, including the declared floor `0.21.0` |
| Antigravity CLI | `agy 1.6.4` | other versions; agy 1.4+ renamed its file tools and the plugin does not bridge the new names ([upstream #19](https://github.com/neerazz/hermes-antigravity-oauth/issues/19)) |
| OS and Python | Linux, Python 3.14 locally; CI runs Python 3.11 and 3.12 on Linux and macOS | Windows |
| Account | one consumer Google account | Workspace, Pro and Ultra plans |

What "verified" covers on Hermes v1.1.0: the offline test suite (run file by file, as CI does), plugin discovery through Hermes' provider loader, `hermes plugins list`, `hermes auth status antigravity-oauth`, and one live `hermes chat` turn that returned the expected reply through the plugin and agy. It does **not** cover tool calling, long sessions, context compression, live reasoning or `/usage` against a real Hermes session.

## Known issues

- With `ANTIGRAVITY_WORKSPACE_RULES=1`, requests can fail with `RESOURCE_EXHAUSTED (429)` after minutes of retries even though quota remains ([upstream #27](https://github.com/neerazz/hermes-antigravity-oauth/issues/27), [analysis](docs/compatibility.md#workspace-rules-and-the-429)). Leave it unset.
- agy 1.4 and newer renamed its file tools and the plugin does not bridge the new names ([upstream #19](https://github.com/neerazz/hermes-antigravity-oauth/issues/19)). Plain chat works.
- `/usage` needs agy 1.1.11 or newer.
- On Windows, a hung `/usage` call is cleaned up only with Hermes 0.21.4+ and `psutil` installed. Without them, an agy child process can keep running.
- The auth handler's post-login suggestion can strip a Gemini effort suffix. Use the exact ID from `agy models` instead ([details](docs/internals.md#live-model-ids-and-reasoning)).
- A new `agy` session can be throttled per account with `not currently available in your location` ([upstream #21](https://github.com/neerazz/hermes-antigravity-oauth/issues/21)). It clears after an hour or two without new attempts.

## Install and sign in

npx commands: `install` (default), `login`, `status`, `uninstall`. Flags: `--yes` (also install agy), `--no-login`, `--force`, or a 40-character commit SHA to pin the plugin. Hermes may print `Skipped Node deps`; the plugin is Python.

| Command | Effect |
|---|---|
| `hermes auth add antigravity-oauth` | Runs agy's sign-in and verification prompt (can consume a model turn) |
| `hermes auth status antigravity-oauth` | Checks the session live with `agy models` |
| `hermes auth logout antigravity-oauth` | Prints agy's `/logout` instructions; does not sign you out |

Aliases: `google-antigravity`, `agy-oauth`. For remote sign-in, follow [AGENT_SETUP.md](AGENT_SETUP.md).

## Configuration

| Env var | Default | Purpose |
|---|---|---|
| `ANTIGRAVITY_COMMAND` | `agy` | Path to the agy binary |
| `ANTIGRAVITY_WORKSPACE_RULES` | `0` | `1` writes SOUL and system instructions to workspace `GEMINI.md` instead of inlining them. Can trigger a Google 429 (see Known issues) |
| `ANTIGRAVITY_CONTEXT_LENGTH` | unset | Override Hermes' context metadata ([details](docs/internals.md#context-metadata-and-serving-limits)) |

## Security

The plugin never reads, parses or uploads your OAuth token, but it does expose the token file to the `agy` child by symlink, hard link or copy inside a temporary HOME. Read [SECURITY.md](SECURITY.md) before running it on a shared machine. Report vulnerabilities privately as described there. Never post tokens, OAuth codes, private prompts or conversation databases publicly.

## Support and changes

There is none: issues are turned off and pull requests may go unanswered. Fork it and change what you need under the MIT licence. [CONTRIBUTING.md](CONTRIBUTING.md) has the local setup and per-file test runs.

## Credits and licence

The streaming client, process isolation and keyring checks come from [soyelmismo/hermes-antigravity-subscription](https://github.com/soyelmismo/hermes-antigravity-subscription) (MIT) at `b7ab470`. The auth handler, SOUL delivery, native-tool bridging, live reasoning, usage reporting and the npx installer come from [neerazz/hermes-antigravity-oauth](https://github.com/neerazz/hermes-antigravity-oauth) and its contributors. This fork adds the Hermes v1.1.0 verification, the workspace-rules default and the error-classifier fix.

MIT. See [LICENSE](LICENSE), which keeps the original copyright notices.
