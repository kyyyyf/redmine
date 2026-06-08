# Model
Opus

# Prompt
Based only on results you just got propose exactly 3 defensible slices of #43881 each shippable in about 2h (our bufget)
- what itt delivers, concretely.
- Codebase: what existing files or patterns the fix extends and link to them.
- Real trade-offs: to be consciously accepted
- Verifications: unit/integration/e2e test/curl + manual check (i have installed version) and why such level
- Risks: migration required, new dependencies appeared, schema decisions. Anything that affects our budget.

Rank them:
scoping judgment > AI-workflow > codebase-fit > working-software > comms.
Recommend ONE. Be honest if a slice is easy but weak - write about it.

## AI response (trimmed)
Based strictly on what the research surfaced, here are three 2-hour slices. I'll be blunt about
  which are weak.

  ---
  Slice A — Enforce a maximum lifetime on API keys (expiration)

  What it delivers, concretely: A global admin setting (e.g. rest_api_key_max_lifetime, in days,
  default 0 = never, preserving today's behavior). When set, any API-key request whose token
  created_on is older than the limit gets the existing 401 + WWW-Authenticate response. The user
  regenerates via the existing "My account" UI.

  Codebase / patterns extended:
  - The validity_days parameter that already exists but is unused for api: Token.find_token
  (app/models/token.rb:118-133, the check at line 130) and find_active_user (line 99-103).
  - Thread a value through User.find_by_api_key (app/models/user.rb:553-555) by reading the Setting —
  mirrors how verify_session_token already reads Setting.session_lifetime
  (app/models/user.rb:483-484).
  - Setting added in config/settings.yml + locale + admin form (standard Redmine pattern). [unverified
  — I did not read settings.yml; I'm assuming the conventional plumbing.]

  Trade-offs consciously accepted:
  - Expiry is computed from created_on, not last-used (last-used needs a column / #43938).
  - Still one API token per user (max_instances: 1, app/models/token.rb:48) — not GitHub-style
  multiple named tokens.
  - Global policy, not per-token. Turning it on can break automation using old keys (mitigated by
  default 0).

  Verification (and why this level):
  - Unit (test/unit/token_test.rb): extend the existing find_token ... with_validity tests (line
  121, 136) for the api path.
  - Integration (test/integration/api_test/authentication_test.rb): create a token, backdate
  created_on, assert :unauthorized; fresh token asserts :ok. Mirrors existing tests at line 58-98.
  - Manual curl against your install: curl -H "X-Redmine-API-Key: <key>" .../users/current.xml.
  - Unit+integration is the right level: pure server-side logic, no new UI flow → e2e is overkill.

  Risks / budget: No migration (created_on already exists, db/schema.rb:553). No new dependency.
  Schema decision: none. Main budget consumer is the Setting + admin-form wiring, not the logic.

  ---
  Slice B — Read-only scope for API-key requests (scopes)

  What it delivers, concretely: A setting that, when on, restricts API-key-authenticated requests to
  safe methods (GET), returning 403 on writes — a coarse "read-only API key" capability.

  Codebase / patterns extended:
  - The OAuth scope machinery already threaded through authorization: user.oauth_scope
  (app/models/user.rb:115), consumed in Role#allowed_to?(action, scope) → allowed_permissions
  (app/models/role.rb:204, 304-310), set in find_current_user
  (app/controllers/application_controller.rb:138).
  - Hook the same path for the api-key branch (application_controller.rb:131-133).

  Trade-offs consciously accepted:
  - Global, not per-token — there's no per-token scope storage without a schema change, so true
  per-key scopes are out of 2h scope. This is the honest ceiling.
  - Reusing oauth_scope has a side effect: authorized_by_oauth? flips true and admin? then requires an
  :admin scope (app/models/user.rb:737-748). Either accept that coupling or introduce a parallel
  api_scope attribute — extra work.

  Verification (and why): Integration tests in authentication_test.rb (GET ok, POST 403); unit on
  Role#allowed_to? with scope. Integration-level because the behavior is request-method gating; no UI.

  Risks / budget: No migration, no dependency if kept to read-only-via-setting. But the oauth_scope
  side-effect on admin? is a real correctness trap, and "scopes" as the issue means it (per-token,
  project-restricted) genuinely needs a migration — so this slice under-delivers against the issue's
  intent and risks looking like scope-theater.

  ---
  Slice C — Per-API-key rate limiting with HTTP 429 (rate limiting)

  What it delivers, concretely: A before_action that counts requests per api-key (or IP) in a window
  and returns 429 when exceeded.

  Codebase / patterns extended: Nothing exists to extend — research confirmed zero rate-limiting, no
  rack-attack, no 429 handling anywhere in app/controllers, lib/redmine, config, Gemfile [verified].
  Would bolt onto user_setup/find_current_user (application_controller.rb:102-173) or add middleware.

  Trade-offs consciously accepted: A correct, distributed-safe limiter needs a shared store.
  Hand-rolling on Rails.cache in 2h is fragile (race conditions, no sliding window); doing it right
  means adding rack-attack.

  Verification (and why): Hard to unit-test deterministically (time/window-dependent); needs
  integration with a fake cache + manual curl loop to trip 429. The fact that it's awkward to test
  cheaply is itself a signal it doesn't fit a 2h slice.

  Risks / budget: New dependency (rack-attack) → Gemfile + bundle install + config initializer, or
  fragile custom code. Highest budget risk and highest chance of a half-working result. Honestly the
  weakest slice.

  ---
  Ranking (by your lattice: scoping judgment > AI-workflow > codebase-fit > working-software > comms)

  A — Expiration
  Scoping judgment: ★ tightest: one setting, one behavior, default-off
  AI-workflow: mechanical, easy to verify with agents
  Codebase-fit: ★ reuses unused validity_days param + session_lifetime pattern
  Working software: ships fully working, no migration
  Comms: clear story
  ────────────────────────────────────────
  B — Read-only scope
  Scoping judgment: medium: honest ceiling but under-delivers vs "scopes"
  AI-workflow: ok
  Codebase-fit: good (oauth_scope plumbing) but side-effect trap
  Working software: works, but coarse
  Comms: "scope-theater" risk
  ────────────────────────────────────────
  C — Rate limit
  Scoping judgment: weakest: can't do it right in 2h
  AI-workflow: hard to test
  Codebase-fit: ★ none — greenfield
  Working software: likely half-working
  Comms: overpromises

  Recommendation: Slice A (expiration).

  It's the strongest on the two highest-weighted axes. Scoping judgment: it's genuinely a complete,
  shippable unit of #43881's #1 ask, with a default that changes nothing until an admin opts in.
  Codebase-fit: it activates a validity_days code path that already exists and is currently dead for
  api keys, and copies the established session_lifetime precedent — minimal new surface. No migration,
  no dependency, easy deterministic tests at exactly the right level.

  Honest caveat: Slice A is also the easiest, and it's narrower than the issue's GitHub-style vision
  (multiple named, hashed, per-token tokens). It does not move toward multiple/hashed tokens — those
  need a schema change and are a separate, larger effort. If the goal is to seed the bigger
  architecture, A is weak as a foundation. But for "defensible, shippable in 2h, real security value,
  low risk," A wins clearly.

  Slice C I'd actively avoid at this budget — the dependency/correctness cost makes a 2h "done" claim
  dishonest.