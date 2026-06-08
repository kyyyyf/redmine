# SPEC: API Key Maximum Lifetime (expiration)

Slice of [Redmine #43881](https://www.redmine.org/issues/43881). Target: Redmine 6.1.2, branch `feature/my-auth-fix`.

## Chosen slice
Add a global admin setting `rest_api_key_max_lifetime` (integer, days, default `0` = never expire). When set to N > 0, any API-key-authenticated request whose token `created_on` is older than N days is rejected with the existing `401 + WWW-Authenticate` response. Users regenerate the key via the existing "My account" UI. Default `0` preserves today's behavior (keys never expire).

## Why this slice
Weighed against the issue's other two asks:
- **vs. Rate limiting** — no foundation exists (no `rack-attack`, no `429` handling anywhere [verified]). Doing it correctly needs a new dependency + shared store; a 2h hand-roll would be fragile/race-prone. Highest budget risk.
- **vs. Scopes** — true per-token scopes need a schema change. The only reusable mechanism is OAuth's `user.oauth_scope` (`app/models/user.rb:115`, consumed in `app/models/role.rb:204,304-310`), and reusing it flips `authorized_by_oauth?` so `admin?` then demands an `:admin` scope (`app/models/user.rb:737-743`) — a correctness trap. Would under-deliver vs. the issue's intent.
- **Expiration wins on codebase-fit:** it activates the `validity_days` parameter of `Token.find_token` (`app/models/token.rb:113`, check at line 130) that is **currently dead for the API path** — `User.find_by_api_key` (`app/models/user.rb:553-554`) calls `find_active_user('api', key)` with no validity argument, so it defaults to `nil` and the check short-circuits. Only `autologin` (`user.rb:256`) and `twofa_session` (`account_controller.rb:254`) exercise it today. It also mirrors the established `Setting.session_lifetime` precedent (`config/settings.yml:67`, `app/models/user.rb:483`). No migration, no dependency.

## Explicitly deferred
- **Scopes** — needs per-token storage (schema) or risky reuse of `oauth_scope`; out of 2h budget.
- **Rate limiting** — needs a new gem + shared counter store; cannot be done correctly in 2h.
- **Multiple / hashed named tokens** — `Token.action='api'` is capped at `max_instances: 1` (`app/models/token.rb:48`) and stored plaintext; GitHub-style multiple/hashed tokens require a schema change.

## Assumptions (confirmed)
- Setting unit is **days**, passed straight into `Token.find_token`'s `validity_days`. **No change to `token.rb`; no minute/day conversion.**
- **Default `0` = never expires.** Implemented by `find_by_api_key` passing `nil` (not `0`) to `find_active_user` when the setting is `0` — `0.days.ago` would otherwise reject all tokens (`token.rb:130`). Guard lives entirely in `user.rb`.
- Expiry is computed from token **`created_on`, not last-used** (last-used tracking is #43938, deferred).
- UI is a **plain integer field** via `setting_text_field :rest_api_key_max_lifetime` in `app/views/settings/_api.html.erb` — **no new options helper**.

## Implementation surface
1. `config/settings.yml` — add `rest_api_key_max_lifetime` block (copy `session_lifetime` format, lines 67-70).
2. `config/locales/en.yml` — add `setting_rest_api_key_max_lifetime:` (near line 503).
3. `app/models/user.rb:553-555` — `find_by_api_key` reads the setting, passes `nil` if `<= 0` else integer days to `Token.find_active_user('api', key, days)`.
4. `app/views/settings/_api.html.erb` — one line: `<p><%= setting_text_field :rest_api_key_max_lifetime %></p>`.

## Verification plan
**4 automated tests** (level chosen: server-side gating logic, no new UI flow → unit proves the lifetime math, integration proves the 401 fires through `find_current_user`; no e2e needed):

- **Unit — `test/unit/token_test.rb`** (model on lines 121 & 136):
  1. `test_find_by_api_key_should_return_nil_when_older_than_max_lifetime` — setting > 0, backdated `created_on`, assert nil.
  2. `test_find_by_api_key_should_return_user_within_max_lifetime` — setting > 0, fresh token, assert user (and `0` = never as an inline case).
- **Integration — `test/integration/api_test/authentication_test.rb`** (model on lines 58-63 & 86-91):
  3. `test_api_should_deny_expired_api_key` — setting > 0, backdated token, GET `/users/current.xml`, assert `:unauthorized`.
  4. `test_api_should_accept_api_key_within_max_lifetime` — setting > 0, fresh token, assert `:ok`.

Run: `ruby test/unit/token_test.rb` and `ruby test/integration/api_test/authentication_test.rb`.

**Manual curl smoke check** (against installed instance, final confirmation only):
- `curl -H "X-Redmine-API-Key: <key>" <host>/users/current.xml` → `200` with fresh token; backdate token `created_on` in `rails console`, repeat → `401`.

**Manual UI checks (by user):**
- Admin → Settings → API tab shows the new integer field; saving persists; label renders from locale.
- Setting `0` → API key works indefinitely (no regression).
