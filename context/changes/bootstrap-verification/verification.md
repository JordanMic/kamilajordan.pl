---
bootstrapped_at: 2026-12-16T23:48:29Z
starter_id: angular
starter_name: Angular
project_name: kamilajordan
language_family: js
package_manager: npm
cwd_strategy: subdir-then-move
bootstrapper_confidence: verified
phase_3_status: ok
audit_command: npm audit --json
---

## Hand-off

```yaml
starter_id: angular
package_manager: npm
project_name: kamilajordan
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: verified
  path_taken: custom
  quality_override: false
  self_check_answers:
    typed: true
    from_official_starter: true
    conventions: false
    docs_current: true
    can_judge_agent: true
  has_auth: true
  has_payments: false
  has_realtime: true
  has_ai: true
  has_background_jobs: true
```

**Why this stack** (verbatim):

Solo developer building a single-wedding web app (≤ 100 guests) over a 36-week after-hours timeline with a hard deadline of 2027-09-18. Custom path, because the owner explicitly wants a modern Angular SPA (signals, resources, lazy-loading, @defer, standalone components) organized with DDD; Angular passes all four agent-friendly gates, and the long timeline absorbs its steeper ramp, which the registry flags as a cost for solo MVPs. Auth (guest codes plus admin login with recovery), realtime (live admin game view, cross-device task lock), AI (automatic photo verification) and scheduled work (game start/end, timed task unlocks) are in scope; payments are not. Angular covers only the frontend, so the backend and large-media storage must be chosen separately. The owner prefers managed hosting, and Cloudflare Pages is the provisional target (domain registered at OVH, pointed via DNS), pending /10x-infra-research. GitHub Actions with auto-deploy on merge. The self-check flagged conventions as not yet confident, so the agent instruction file should spell out the DDD folder layout and modern Angular idioms.

**User note at confirmation**: the project language is TypeScript. `language_family: js` is the registry's JS/TS (npm) ecosystem bucket and only drives the audit-command lookup. Angular CLI scaffolds TypeScript (strict) by default. No override applied.

## Pre-scaffold verification

| Signal      | Value                                              | Severity | Notes                                                    |
| ----------- | -------------------------------------------------- | -------- | -------------------------------------------------------- |
| npm package | @angular/cli v22.3.2 published 2026-12-16          | fresh    | resolved from cmd_template (`npx @angular/cli new`)      |
| GitHub repo | not run                                            | n/a      | card `docs_url` is https://angular.dev (not a GitHub URL) |

Local toolchain at run time: Node v24.22.0, npm 10.9.1.

## Scaffold log

**Registry cmd_template**: `npx @angular/cli new {name} --defaults --routing --style scss --skip-tests --ssr false`
**Resolved invocation**: `NG_CLI_ANALYTICS=false npx --yes @angular/cli new kamilajordan --directory .bootstrap-scaffold --skip-git --defaults --routing --style scss --skip-tests --ssr false`
**Deviation from template**: Angular CLI rejects `.bootstrap-scaffold` as a project name (names must start with a letter). The name was set to `project_name` (`kamilajordan`) and the temp directory passed via `--directory`. `--skip-git` was added because bootstrapper does not initialise git. `--yes` / `NG_CLI_ANALYTICS=false` were added to avoid interactive prompts.
**Strategy**: subdir-then-move
**Exit code**: 0
**Files moved**: 13 top-level entries (.editorconfig, .prettierrc, .vscode/, angular.json, node_modules/, package.json, package-lock.json, public/, README.md, src/, tsconfig.app.json, tsconfig.json, tsconfig.spec.json)
**Conflicts (.scaffold siblings)**: none
**.gitignore handling**: append-merged, then reverted to the original. All scaffold lines already existed in the cwd `.gitignore`, but the first pass's de-dupe missed them because of CRLF line endings. The duplicated block was removed. The net result is that the cwd `.gitignore` is unchanged.
**.bootstrap-scaffold cleanup**: deleted

Installed framework versions: @angular/* ^22.2.0, @angular/build and @angular/cli ^22.2.3, TypeScript ~6.0.2, rxjs ~7.8.0, prettier ^3.8.1. No test runner was installed (`--skip-tests`), although `package.json` still carries `"test": "ng test"`.

## Post-scaffold audit

**Tool**: npm audit --json
**Summary**: 0 CRITICAL, 0 HIGH, 0 MODERATE, 0 LOW (0 info)
**Direct vs transitive**: 0/0/0/0 direct of total 0/0/0/0 (393 dependencies: 11 prod, 383 dev, 174 optional)

#### CRITICAL findings

None.

#### HIGH findings

None.

#### MODERATE findings

None.

#### LOW / INFO findings

None.

## Hints recorded but not acted on

| Hint                    | Value                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| bootstrapper_confidence | verified                                                                                               |
| quality_override        | false                                                                                                  |
| path_taken              | custom                                                                                                 |
| self_check_answers      | typed: true, from_official_starter: true, conventions: false, docs_current: true, can_judge_agent: true |
| team_size               | solo                                                                                                   |
| deployment_target       | cloudflare-pages                                                                                       |
| ci_provider             | github-actions                                                                                         |
| ci_default_flow         | auto-deploy-on-merge                                                                                   |
| has_auth                | true                                                                                                   |
| has_payments            | false                                                                                                  |
| has_realtime            | true                                                                                                   |
| has_ai                  | true                                                                                                   |
| has_background_jobs     | true                                                                                                   |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified — happy hacking.

Useful manual steps in the meantime:
- `git init` (if you have not already) to start your own repo history.
- Review any `.scaffold` siblings the conflict policy created and decide which version of each file to keep (none this run).
- Address audit findings per your project's risk tolerance — the full breakdown is in this log (none this run).
- Add a test runner (`--skip-tests` was used), since `npm test` currently has nothing to run.
