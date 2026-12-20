# Releasing Instruction Health

Keep numeric tags. Update `.claude-plugin/plugin.json`, both versions in `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json` and `plugin/.claude-plugin/plugin.json` together. Root installs follow main, so test them before merge.

## Before merging

Run these checks from the repository root.

```sh
claude plugin validate --strict .
claude plugin validate --strict --profile directory ./plugin
npx skills add . --list
```

In a clean project, install from the PR branch with `npx skills add https://github.com/ivan-magda/instruction-health-skills/tree/<branch>` and try each skill by name. For upgrades, keep a second project on the prior version. After merging, run `npx skills update -p --source ivan-magda/instruction-health-skills` there and check the paths and commit in `skills-lock.json`.

Test both distributions. Run the root hook suites and check the reminder payloads, including paths with spaces.

```sh
sh tests/hook-unit-tests.sh
python3 tests/codex-hook-tests.py
```

Install the Claude Code and Codex repository plugins using the README. Confirm both skills and the two hook events. Upgrade from the previous version in an isolated profile. Run `claude --plugin-dir ./plugin` separately and check that the Directory edition offers both skills without hook events. Submit only `plugin` for the Directory.

## Publishing

Before future merges, check the tracked branch and Auto-publish setting. Once listed, a passing update on the tracked branch can go live before you tag a GitHub release.

Validate the PR branch in Claude Directory with plugin path `plugin`. After merge, compare the reviewed tree with `main` and inspect any differences. Validate `main` again and confirm the portal shows its current SHA. Increment the plugin version for each release and keep its marketplace entry in sync. Check existing tags and GitHub Releases before tagging. Publish a GitHub Release from the verified tag with upgrade notes. Submit the first version for review as a separate step. Track the security scan and policy decision in Versions.
