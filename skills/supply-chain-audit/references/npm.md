# npm hardening checks

For npm 12.

## Recommended configuration

A hardened setup for npm 12. If a recommended value is also the default, it applies even when the key is missing, so a missing key is not a finding. Only a value that weakens it is. If the recommended value is not the default, suggest it whenever it is missing.

### `.npmrc`

| Setting | Recommended | npm 12 default |
|---|---|---|
| `min-release-age` | `1` or more (days) | `null`: no delay |
| `min-release-age-exclude` | unset, or only scopes the project owns | unset |
| `engine-strict` | `true` | `false` |
| `package-lock` | `true` (default) | `true` |
| `dangerously-allow-all-scripts` | `false` (default) | `false` |
| `allow-scripts-pin` | `true` (default) | `true` |

The non-default lines to add:

```ini
min-release-age=1
engine-strict=true
```

### `package.json`

| Field | Recommended | Default |
|---|---|---|
| `allowScripts` | pinned entries, only for packages whose install scripts are needed | unset: every dependency install script is blocked |
| `packageManager` (exact) or `devEngines.packageManager` (range) | at least one; if both are set, the exact version must fall inside the range | unset |
| `engines.npm` | a range that accepts the pinned version | unset |
| `engines.node` | the Node range the project supports, enforced by `engine-strict` | unset |

```json
{
  "engines": {
    "npm": ">=12.0.0",
    "node": "<supported range>"
  }
}
```

## Detect the npm version

Before scoring findings, determine the npm version the project expects. Check, in order:
1. `packageManager` (`"npm@x.y.z"`) or `devEngines.packageManager` (range) in `package.json`
2. `engines.npm` in `package.json`
3. Verify installed version and suggest adding it to the config.

## Settings to check

### Release-age quarantine
- `min-release-age` in `.npmrc` delays installing newly published versions, in days (pnpm's `minimumReleaseAge` uses minutes). It is off unless set. Report it missing or `0` (**High**).
- `min-release-age-exclude` lets listed packages skip the delay. Report broad patterns or unexplained entries (**Medium**).

### Install-script gating
- npm blocks dependency install scripts unless the package is listed in `allowScripts` in `package.json`. `npm approve-scripts` and `npm deny-scripts` maintain the list.
- A name-only `true` entry lets every future version of that package run scripts. Report it and suggest a pinned entry such as `pkg@1.2.3` (**Low**).
- `allow-scripts-pin=false` makes `npm approve-scripts` write name-only entries. Report it (**Low**).
- `dangerously-allow-all-scripts=true` in `.npmrc`, or `--dangerously-allow-all-scripts` on a command, runs every dependency install script regardless of the list. Report it in `.npmrc`, in CI or in `package.json` scripts (**High**).

### Engine strictness
- **`engine-strict=true`** in `.npmrc`. Without this, the `engines` field is advisory (warnings only).
- **Medium** severity if missing.

### Lockfile
- **`package-lock=true`** is the default — explicitly setting it `false` is **Critical**.
- `package-lock.json` must exist and be committed (not in `.gitignore`).
- CI must use `npm ci` (checked in the CI/CD section of `SKILL.md`).
- **Critical** if lockfile is gitignored or deleted.

### Manager pinning
- `packageManager` (`"npm@x.y.z"`) or `devEngines.packageManager` in `package.json` pins the npm version. Report it if neither is set (**Medium**).
- If both are set, the `packageManager` version must fall inside the `devEngines.packageManager` range. Report a mismatch (**Medium**).
- `packageManager` only works through Corepack. Corepack doesn't install its npm shim unless asked to (`corepack enable npm`), and Node.js 25 and later don't include Corepack. npm checks `devEngines.packageManager` itself.
- `onFail: ignore` or `onFail: warn` on `devEngines.packageManager` lets a different npm version run. Report it unless another tool manages the version (**Medium**).
- `engines.npm` is a backstop range. Report it if missing (**Low**).

## When npm is not the primary manager

If `package-lock.json` is absent and another package manager's lockfile is present, npm settings are still relevant as a fallback (in case a contributor accidentally runs `npm install`). A `devEngines.packageManager` entry naming the real manager, such as `pnpm`, makes npm refuse to run. Suggest it if missing (**Low**).
