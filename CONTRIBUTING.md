# Contributing
**This fork is provided as-is and not maintained. Issues are off and pull requests may go unanswered.** The notes below are for working on your own copy.

Keep pull requests focused and include reproducible evidence. Report vulnerabilities through [SECURITY.md](SECURITY.md), never public issues.

## Local setup and offline checks
Use Python 3.11 and Node.js 18+ with Git and Bash. From a fresh clone, run:

```bash
git clone https://github.com/abacusbtc/hermes-antigravity-oauth.git
cd hermes-antigravity-oauth
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
git clone https://github.com/NousResearch/hermes-agent.git .hermes-agent
git -C .hermes-agent checkout 064c0c9df2d1df27a813b5978bcd11fd757dcb2d
export PYTHONPATH="$PWD/.hermes-agent:$PWD"
export HERMES_DISABLE_LAZY_INSTALLS=1
for t in tests/test_*.py; do python "$t" || exit; done
node bin/cli.js --help
```

Setup downloads dependencies; the checks need no credentials or agy login. The environment flag prevents Hermes from installing/relaunching runtimes for isolated test homes; missing dependencies still fail normally. Run each test file in a separate Python process: combined pytest collection leaks registry monkeypatches between files. Keep `.venv/` and `.hermes-agent/` out of your PR.

## Before opening a PR
- Describe the problem, behavior change, and relevant issue. Include a regression test for code changes.
- Record exact commands, results, skipped checks, OS, Python, Node, and Hermes revision. Separate offline proof from live account checks.
- Check platform-specific behavior explicitly. Linux/macOS CI does not validate Windows; a platform badge is not test evidence.
- Follow the [PR template](.github/pull_request_template.md) and get passing CI before merge. This is contributor policy, not a claim that branch protection is configured.

Use [the architecture/source map](docs/architecture.md) to locate runtime boundaries. Preserve official agy OAuth ownership and Hermes approval behavior; workspace isolation is not a security sandbox. Never attach tokens, OAuth codes, private prompts, conversation databases, or unredacted account output.

## Live checks and releases
Live sign-in and model calls are optional, require account-owner consent, and may consume quota. Bare `node bin/cli.js` installs and starts login; `status` performs a live authentication check. Use `--help` for an offline smoke check.

This fork publishes no npm or GitHub Packages release. Users install straight from Git (`hermes plugins install` or `npx github:abacusbtc/hermes-antigravity-oauth`); a release is a Git tag, `vX.Y.Z`, on `main` after CI passes, with the version in `plugin.yaml` and `package.json` bumped in the same PR. See [docs/compatibility.md](docs/compatibility.md) for how to re-verify a new Hermes release.
