# Compatibility and verification

This page records what was actually checked for this fork, what was found, and how to repeat the checks against a newer Hermes Agent. Nothing here is a guarantee: read the [disclaimer](../README.md) first.

## What was verified (2026-12-25)

| Layer | Result |
|---|---|
| Hermes Agent `v1.1.0` (`064c0c9`), Python 3.14, Linux | All 17 test files pass when run one per process, as CI does |
| Plugin discovery | Hermes' provider loader finds `antigravity-oauth` as a user plugin; the alias `agy-oauth` resolves to the same profile |
| `hermes plugins list` | The plugin shows as enabled with its manifest (`manifest_version: 2`, `requires_hermes: ">=0.21.0"`) |
| `hermes auth status antigravity-oauth` | Reports signed in and lists the account's models through `agy models` |
| Live turn: `hermes chat -Q --provider antigravity-oauth -m gemini-4-hydrogen-low` | Returned the requested one-word reply in about 34 s with default settings, on agy 1.6.4 and one consumer Google account |

Not verified: tool calling through the native-tool bridge, long sessions and compression, live reasoning delivery, `/usage` inside a real session, Windows, macOS, Workspace/Pro/Ultra accounts, and any Hermes release other than `v1.1.0`. The floor `requires_hermes: ">=0.21.0"` is inherited from upstream and was not re-tested.

Running every test file in a single `pytest` process reports dozens of failures on this setup. They are cross-file leakage of the provider registry and mocks, not product failures; each file passes alone. CI therefore runs one file per process, and so should you.

## Workspace rules and the 429

Symptom: with the plugin's default configuration before this change, every model call ended in `Antigravity model error: RESOURCE_EXHAUSTED (code 429)`. It took two to four minutes because agy retried with growing delays and Hermes then retried the whole call. `agy`'s own log (`~/.gemini/antigravity-cli/log/`) shows the 429 arriving from Google's backend (`machine_generate ... transport error (ResourceExhausted, HTTP 429)`) less than a second after the request, so it is not a local timeout and not the account's real quota.

What isolated it. Every run used `agy 1.6.4 --input-format stream-json --output-format stream-json --disable-slash-commands --model gemini-4-hydrogen-low` in a private HOME holding only the token link, and asked for one word. "Error steps" counts `error_message` steps in agy's stream.

| Workspace `GEMINI.md` | Prompt | Result |
|---|---|---|
| none | trivial | answers |
| none | the plugin's real formatted prompt | answers |
| `# Rules` / `Be brief.` | trivial | answers |
| the plugin's tool-contract text | trivial | answers |
| the plugin's full Hermes persona rules | trivial | error steps, then 429 |
| only `You are Hermes Agent, built by Nous Research.` | trivial | error steps, then 429, repeatably |
| none (rules off), full Hermes `v1.1.0` turn with its system prompt inline | Hermes' real prompt | answers in 34 s |

So the failure follows the content of the workspace rules file, deterministically and sequentially, not load, quota or the isolated HOME (a plain `agy -p` call answered while the plugin's call was being rejected). One earlier parallel run suggested that persona text without the identity sentence also fails; treat the exact trigger as unknown. What changed in this fork: the rules file is now opt-in (`ANTIGRAVITY_WORKSPACE_RULES=1`). The same symptom is open upstream as [#27](https://github.com/neerazz/hermes-antigravity-oauth/issues/27). This was observed on one account and one agy version; other accounts may not see it.

## Re-verifying a new Hermes release

Do this in a scratch directory on a disk with about 2 GB free. A Hermes chat turn starts a gateway and writes a large state directory, so point `HERMES_HOME` at a throwaway path **before the first step** (merely importing Hermes creates `~/.hermes` otherwise) and delete it afterwards.

```bash
export HERMES_HOME="$(mktemp -d)"

# 1. Get the Hermes release under test and the plugin's test dependencies
git clone --depth 1 --branch <tag> https://github.com/NousResearch/hermes-agent.git .hermes-agent
python3 -m venv .venv && . .venv/bin/activate
python -m pip install -e .hermes-agent -r requirements-dev.txt
export PYTHONPATH="$PWD/.hermes-agent:$PWD" HERMES_DISABLE_LAZY_INSTALLS=1

# 2. Offline suite, one process per file (never one combined pytest run)
for t in tests/test_*.py; do python "$t" || break; done

# 3. Loader, listing and auth against a throwaway Hermes home
unset PYTHONPATH   # the plugin's flat module names must not shadow Hermes' own
mkdir -p "$HERMES_HOME/plugins/model-providers/antigravity-oauth"
rsync -a --exclude .git --exclude .venv --exclude .hermes-agent --exclude tests ./ "$HERMES_HOME/plugins/model-providers/antigravity-oauth/"
hermes plugins list | grep antigravity-oauth
hermes auth status antigravity-oauth

# 4. One live turn (uses a little of your Antigravity quota)
hermes chat -Q --provider antigravity-oauth -m "$(agy models | awk -F'\t' 'NR>1 {print $1; exit}')" -q 'Reply with exactly the single word: PONG'

# 5. Clean up (Linux): stop only the processes using the throwaway home, then delete it and the checkout.
#    The gateway's command line does not contain the path, so match its environment instead.
for e in $(grep -lsz "^HERMES_HOME=$HERMES_HOME\$" /proc/[0-9]*/environ); do kill "$(basename "$(dirname "$e")")"; done
rm -rf "$HERMES_HOME" .hermes-agent .venv
rm -f ~/.local/state/hermes/gateway-locks/host-gateway.json   # skip if you also run a real Hermes here
```

The test suite also leaves small `/tmp/agy_*` and `/tmp/tmp*` fixture directories behind.

When all five steps pass, bump the Hermes pin in `.github/workflows/ci.yml` and `CONTRIBUTING.md`, update the table above with the new tag and date, and open a PR. If step 4 returns a 429, run `agy` directly with the same model first to separate an account or Google-side problem from a plugin problem, and check agy's log as described above.
