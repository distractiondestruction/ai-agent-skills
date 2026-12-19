# pnpm hardening checks

For pnpm 12.

## Recommended configuration

A hardened setup for pnpm 12. If a recommended value is also the default, it applies even when the key is missing, so a missing key is not a finding. Only a value that weakens it is. If the recommended value is not the default, suggest it whenever it is missing.

### `pnpm-workspace.yaml`

| Setting | Recommended | pnpm 12 default |
|---|---|---|
| `minimumReleaseAge` | `1440`, set explicitly | `1440` |
| `minimumReleaseAgeStrict` | `true` (default once `minimumReleaseAge` is set explicitly) | `true` if `minimumReleaseAge` is set explicitly (since 12.2), otherwise `false` |
| `minimumReleaseAgeExclude` | unset, or exact versions with a reason | unset |
| `blockExoticSubdeps` | `true` (default) | `true` |
| `strictDepBuilds` | `true` (default) | `true` |
| `allowBuilds` | only packages whose install scripts are needed | unset: every dependency build is blocked |
| `dangerouslyAllowAllBuilds` | `false` (default) | `false` |
| `trustPolicy` | `no-downgrade` | `off` |
| `trustPolicyExclude` | unset, or exact versions with a reason | unset |
| `trustLockfile` | `false` (default) | `false` |
| `engineStrict` | `true` | `false` |
| `verifyDepsBeforeRun` | `install` (default) | `install` |
| `pmOnFail` | `download` (default) | `download` |

Set `minimumReleaseAge` explicitly even though it matches the default: only an explicit value turns `minimumReleaseAgeStrict` on. With strict mode off, pnpm falls back to a version younger than the quarantine when nothing older matches the range.

The non-default lines to add:

```yaml
minimumReleaseAge: 1440
trustPolicy: no-downgrade
engineStrict: true
```

### `package.json`

| Field | Recommended | Default |
|---|---|---|
| `packageManager` (exact) or `devEngines.packageManager` (range) | at least one; if both are set, the exact version must fall inside the range | unset |
| `engines.pnpm` | a range that accepts the pinned version | unset |
| `engines.node` | the Node range the project supports, enforced by `engineStrict` | unset |

```json
{
  "engines": {
    "pnpm": ">=12.0.0",
    "node": "<supported range>"
  }
}
```

## Detect the pnpm version

Before scoring findings, determine the pnpm version the project expects. Check, in order:
1. `devEngines.packageManager` (range) or `packageManager` (exact version) in `package.json`
2. `engines.pnpm` in `package.json`
3. Verify installed version and suggest adding it to the config.

## Settings to check

pnpm checks settings from `pnpm-workspace.yaml`. A setting in `.npmrc` or in the `pnpm` field of `package.json` has no effect since pnpm 11. Report it and suggest moving it to `pnpm-workspace.yaml` (**Medium**).

### Release-age quarantine
- `minimumReleaseAge` delays installing newly published versions, so a malicious release has a higher chance of being found and removed. Report it if it is lowered below the default (**Medium**) or set to `0` (**Critical**).
- `minimumReleaseAgeExclude` lets listed packages skip the delay. Report broad patterns or unexplained entries (**Medium**).

### Install-script gating
- `allowBuilds` lists the packages allowed to run install scripts. All others are blocked.
- `strictDepBuilds` makes the install fail when a dependency has build scripts that `allowBuilds` doesn't cover. With `false`, pnpm only warns, so new build scripts can go unnoticed. Report `false` (**Low**).

### Exotic source blocking
- `blockExoticSubdeps` When set to true, only direct dependencies (those listed in your root package.json) may use exotic sources (like git repositories or direct tarball URLs). All transitive dependencies must be resolved from a trusted source, such as the configured registry, workspace packages, or trusted GitHub repositories (node, bun, deno). Report `false` (**High**).

### Trust policy
- `trustPolicy: no-downgrade` fails the install when a version has weaker publishing evidence than earlier ones. It is opt-in. Suggest adding it (**Low**).
- `trustPolicyExclude` lets listed packages skip the check. Report broad patterns or ask for the reasons (**Medium**).

### Lockfile verification
- `trustLockfile: true`, or `--trust-lockfile` on an install, skips re-checking the lockfile against release age, trust policy and exotic-source blocking. Report it (**High**).

### Manager pinning
- `devEngines.packageManager` or `packageManager` in `package.json` pins the pnpm version. Report it if neither is set (**Medium**).
- If both are set, the `packageManager` version must fall inside the `devEngines.packageManager` range. Report a mismatch (**Medium**).
- `pmOnFail: ignore` turns off the `packageManager` check. Report it unless another tool manages the version (**Medium**).
- `engines.pnpm` is a backstop range. Report it if missing (**Low**).

### Engine strictness
- **`engineStrict: true`** in `pnpm-workspace.yaml`. When `true`, pnpm refuses to install packages whose `engines` declare incompatibility with the running Node.
- **Medium** severity if missing.

### Lockfile
- `pnpm-lock.yaml` must exist and be committed (not in `.gitignore`).
- CI installs must use a frozen lockfile, which pnpm does by default in CI when a lockfile is present (checked in the CI/CD section of `SKILL.md`).
- **Critical** if lockfile is gitignored or deleted.

### Other relevant keys
- `verifyDepsBeforeRun: false` turns off the dependency check before `pnpm run` and `pnpm exec`. Report it in an otherwise-hardened setup (**Medium**).
- `audit.ignore` lists GHSA advisories that `pnpm audit` skips. Report a long or unexplained list (**Medium**). Example:
  ```yaml
  audit:
    ignore:
      - GHSA-[example]
  ```
