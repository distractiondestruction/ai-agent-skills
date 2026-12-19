---
name: supply-chain-audit
description: Audit a JavaScript/TypeScript project package-manager setup for minimising risk of supply-chain attacks. Checks .npmrc, pnpm-workspace.yaml, package.json and CI/CD config for release-age quarantine, install-script gating, lockfile enforcement, engine strictness and basic CI checks. Use this skill whenever the user mentions a supply-chain audit, supply chain security, hardening dependencies, npm/pnpm setup security review, package-manager security, dependency hardening, install-script safety — even when they don't use the exact phrase "supply chain". This skill reports findings with severity ratings; it does not change files without explicit approval.
version: 1.0.2
---

# Supply-chain audit

Use this skill to audit a JS/TS project package-manager setup for defenses against supply-chain attacks. This skill does not check package vulnerabilities (that's `npm audit` / `pnpm audit` / Dependabot territory) — it checks the **defenses** against supply-chain attacks.

The skill **audits and reports** — it does **not** modify files. Propose findings and fixes with estimated importance ratings; the user decides what to apply.

## Why this matters

A registry compromise (account takeover, typosquat, dependency confusion, malicious version published, AI suggesting malicious packages based on random sources) is a serious threat for JS/TS projects. Hardening reduces the likelihood of a malicious package reaching production. The three main areas of defense are:

1. **Time** — quarantine new versions (release-age) so malicious publishes get detected and removed before any install resolves them.
2. **Code execution** — block install/postinstall scripts by default, allowlist only what's needed.
3. **Provenance** — pin the exact version, use the lockfile, and CI action SHAs so the toolchain itself can't be silently swapped.

The audit reports on all three areas across the relevant manager(s) plus CI when it applies to the project.

## Hard rule: verify before declaring anything invalid

Package-manager config changes and depends on the version used. Config keys are added, renamed and removed between releases. **Before claiming a config key, flag, or setting is invalid, deprecated, fabricated, or non-existent, check the package manager's current docs** (use applicable documentation MCP if available, otherwise the official docs and release notes). Training-data recall is not sufficient on security-adjacent claims — a wrong "this isn't a real setting" finding can lead the user to delete real defense settings. If you can't check the docs, say "unverified" rather than asserting.

This rule overrides the usual instinct to answer from memory. The user will lose more from a confidently-wrong audit than from a slower verified one.

## Workflow

1. **Detect the manager(s).** Look for `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`. A project can have multiple lockfiles (legacy / migrating) — audit each manager present. If a package manager's major version used in the project is older than the skill reference documentation, recommend an upgrade and ask whether to research the project's version instead.
2. **Read the relevant files.** Always inspect every file relevant for the task and assume there might be more than one due to a single- or monorepo setup. Look for `.npmrc`, `pnpm-workspace.yaml`, `package.json`, `yarn.config.cjs` / `.yarnrc.yml`, and CI/CD config (see "CI/CD" below).
3. **Ask about the project setup.** This skill is designed for single owners or small teams, not public OSS libraries. Ask the user whether the repo is public / multi-contributor or private / solo or small-team.
4. **Load only the manager references you need.** See "References" section below.
5. **For any setting you are about to call invalid or deprecated, check the docs first.**
6. **Score each finding** using the severity rubric below.
7. **Report** using the report template at the bottom of this file.

## Severity rubric

| Severity | Meaning |
|---|---|
| **Critical** | An open attack path with no compensating control: e.g., no release-age quarantine AND install scripts run unconditionally AND lockfile not enforced in CI. |
| **High** | A defense is missing in a single load-bearing place: e.g., `pnpm dlx` / `npx` in CI fetching packages outside the lockfile. |
| **Medium** | Partial defense — present but weakened: e.g., release-age set but to < 24h; `engines` field set but not enforced via `engineStrict`/`engine-strict`. |
| **Low** | Hygiene / cosmetic: duplicated settings across files, a third-party CI step referenced by tag. |

Bias toward higher severity rather than assuming a problem is not likely to occur.

The severity levels exist to group findings, so the report doesn't overwhelm the user with one long list. They are not a measure of how dangerous a finding is for the project. Say this in the report: the user should still use their own judgement for each finding.

## References

Read `references/pnpm.md` or `references/npm.md` for the package managers the project uses. Don't preload both. Note that they are a reference and do not allow you to assume they are current and set in stone — always check the package manager's current docs before declaring. The reference file is available so you don't skip the check prematurely, not as an exhaustive source of truth.

## Other package managers

This skill does not have references for other package managers. If the project uses another manager, research its hardening settings in its current docs (documentation MCP if available, otherwise the official docs and release notes) and audit them against the same areas this skill specifies. In the report, say that no reference covers that manager and that its findings come from your research.

## CI/CD

If the repository has CI/CD, audit it against the main high value setup listed below, then ask the user if you should research the topic further to propose more changes.

**Find the CI config.** Look for CI config in the repository, such as `.github/workflows/` or other CI-specific files or Docker configs. If you can't find any config ask the user about it. List every CI file you reviewed in the report.

**Check the basics** for every CI workflow you find:

- **Lockfile enforcement.** The install must use the lockfile to use similar hardening as the local development environment. Report if it's missing (**High**).
- **One-off package executions.** `npx`, `pnpm dlx` and similar commands download a package while the job runs, outside the lockfile. Report each one in CI (**High**) and suggest adding the tool as a dev dependency and running it through the project's scripts.
- **Pinned third-party steps.** Reused steps and images, such as GitHub Actions, can be referenced by a tag or a commit SHA. Suggest pinning where a tag is used (**Low**).

As with package managers, check the CI system's current docs before stating how a command or setting behaves.

**Further hardening.** CI systems have more security settings, but this skill doesn't audit them in detail. Add a question under "Open questions for the user" asking whether they want to harden CI further. If they do, research the CI system's current docs after the audit, check which settings apply to the user's goal, and say where those recommendations come from.

## Report template

Use this exact structure so the user can scan findings quickly:

```markdown
# Supply-chain audit — <project name or path>

**Managers detected:** <pnpm | npm | other manager | combinations>
**Files reviewed:** <bullet list of paths>

## Summary
<one-paragraph executive summary: what's already in place, what the biggest gap is>

## Findings

### Critical
- **<short title>** — <what is missing or wrong>
  - File: `<path>` (line N if relevant)
  - Why it matters: <one sentence on the attack path this opens>
  - Suggested fix:
    ```<lang>
    <code block of proposed change>
    ```

### High
<same structure>

### Medium
<same structure>

### Low
<same structure>

## Verified against docs
- <each non-obvious setting you checked in the docs, with the doc section name>
- <list any settings you could NOT verify and flagged as "unverified">

## Open questions for the user
<things you'd want to ask before applying any fix — e.g., "is this repo public and accepts contributions?">
```

If a severity tier has no findings, write "_None._" under it rather than omitting the heading — absence of findings is itself useful signal.

## What this skill does NOT do

- **Does not modify files.** The audit's value is in the report. If the user wants fixes applied, they should approve them after reading the report, then ask explicitly.
- **Does not run installs or scripts.** Read-only inspection only. Don't run `pnpm install`, `npm audit`, this skill's audit should be safe to run against any state of the project.
- **Does not judge package quality** (e.g., "is this trustworthy"). Only on whether it's configured or pinned correctly.
- **Does not analyse dependencies** — that's `npm audit` / `pnpm audit` / Dependabot territory, not this skill.

## Keeping this skill current

Package-manager config changes over time and the references in this skill were last verified by an AI agent on **2026-11-30**. Using the references is not an excuse for avoiding further research or assuming the version from the reference file is the latest.

If the user asks to verify or update the skill's references, then perform a recheck pass:

1. For the package manager used by the repo, check the version line at the top of the reference file against the package manager's current major, and list the setting names and the behaviour each entry describes. Verify which version is the latest version.
2. Check those claims against the package manager's current docs (documentation MCP if available, otherwise the official docs and release notes).
3. Report findings using this structure:
   ```markdown
   # supply-chain-audit reference recheck — <date>

   ## Still accurate
   - <bullet list of claims confirmed unchanged>

   ## Updated since last verification
   - **<setting>** — was `<old>`, now `<new>`. Source: <doc URL>. Action: edit `references/<file>.md` line <N>.

   ## New settings worth adding
   - **<setting>** — added in v<X>. Source: <doc URL>. Suggest adding to `references/<file>.md` under section <Y>.

   ## Could not verify
   - <list anything the docs didn't answer definitively; flag for manual review>
   ```
4. **Do not** silently overwrite the reference files. Show the diffs you'd apply, get the user's approval, then apply. Bad updates to a security skill are worse than staleness.
5. After applying any updates, update the "last verified" date at the top of this section.

## Common false positives to avoid

- **Two `.npmrc` files** — repo root + per-workspace. Often intentional (different settings for different scopes). Don't flag as "duplicate" without checking whether the values differ.
- **npm's `min-release-age` in `.npmrc` and pnpm's `minimumReleaseAge` in `pnpm-workspace.yaml`** — settings for two different tools, not a duplicate.
- **`pnpm dlx` outside CI** (e.g. in a `package.json` script run by humans) — lower severity than in CI because a human is in the loop. Still worth noting but not High.
