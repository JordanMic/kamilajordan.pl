---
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
---

## Why this stack

Solo developer building a single-wedding web app (≤ 100 guests) over a 36-week after-hours timeline with a hard deadline of 2027-09-18. Custom path, because the owner explicitly wants a modern Angular SPA (signals, resources, lazy-loading, @defer, standalone components) organized with DDD; Angular passes all four agent-friendly gates, and the long timeline absorbs its steeper ramp, which the registry flags as a cost for solo MVPs. Auth (guest codes plus admin login with recovery), realtime (live admin game view, cross-device task lock), AI (automatic photo verification) and scheduled work (game start/end, timed task unlocks) are in scope; payments are not. Angular covers only the frontend, so the backend and large-media storage must be chosen separately. The owner prefers managed hosting, and Cloudflare Pages is the provisional target (domain registered at OVH, pointed via DNS), pending /10x-infra-research. GitHub Actions with auto-deploy on merge. The self-check flagged conventions as not yet confident, so the agent instruction file should spell out the DDD folder layout and modern Angular idioms.
