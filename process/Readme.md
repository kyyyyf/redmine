# API Key Maximum Lifetime — Implementation Record

Slice of [Redmine #43881](https://www.redmine.org/issues/43881).
Branch: `feature/my-auth-fix`. Base: Redmine 6.1.2.

---

## What was done

Added a global admin setting `rest_api_key_max_lifetime` (integer, days, default `0`).
When set to N > 0, any request authenticated by an API key whose `created_on` is older
than N days is rejected with `401 + WWW-Authenticate: Basic realm="Redmine API"`.
Default `0` preserves existing behavior: keys never expire.

### Files changed

| File | Change |
|---|---|
| `config/settings.yml` | New `rest_api_key_max_lifetime` block (`format: int`, `default: 0`, `security_notifications: 1`) |
| `config/locales/en.yml` | New locale key `setting_rest_api_key_max_lifetime` |
| `app/models/user.rb` | `find_by_api_key` passes `validity_days` to `Token.find_active_user` when setting > 0, `nil` otherwise |
| `app/views/settings/_api.html.erb` | Plain integer field for the new setting |
| `test/unit/token_test.rb` | 2 new unit tests |
| `test/integration/api_test/authentication_test.rb` | 2 new integration tests |

No migration, no new dependency, no change to `token.rb`.

---

## Why this approach

`Token.find_token` (`app/models/token.rb:113`) already accepts a `validity_days`
parameter that was **dead for the API path**: `User.find_by_api_key`
(`app/models/user.rb:553`) called `Token.find_active_user('api', key)` with no
third argument, so validity was never checked. The fix activates that existing
path. Mirrors the `Setting.session_lifetime` precedent (`config/settings.yml:67`,
`app/models/user.rb:483`).

`0` must map to `nil` (not `0`) at the call site: `0.days.ago` equals "now" and
would reject every token. Guard is in `user.rb` only; `token.rb` is untouched.

---

## Explicitly deferred

- **Scopes** — true per-token scopes need a schema change; the only reusable
  mechanism (OAuth's `oauth_scope`) has a correctness trap (`admin?` check).
- **Rate limiting** — needs a new gem + shared counter store; cannot be done
  correctly without new dependencies.
- **Multiple / hashed named tokens** — `Token.action='api'` is `max_instances: 1`
  and stored plaintext; GitHub-style named tokens require a schema change.
- **Last-used expiry** — expiry is computed from `created_on`, not last-used;
  last-used tracking is tracked in Redmine #43938.

---

## Assumptions

- Setting unit is **days**, passed directly to `Token.find_token`'s `validity_days`.
- Default `0` = never expires.
- Expiry from `created_on`, not last-used.
- Plain integer text field in the API settings tab; no dropdown/options helper.

---

## Automated tests

```sh
ruby test/unit/token_test.rb
ruby test/integration/api_test/authentication_test.rb
```

Or the full suite: `rake test`

Four new tests:
- `test_find_by_api_key_should_return_nil_when_older_than_max_lifetime`
- `test_find_by_api_key_should_return_user_within_max_lifetime`
- `test_api_should_deny_expired_api_key`
- `test_api_should_accept_api_key_within_max_lifetime`

---

## Manual verification

### Prerequisites

- A running Redmine instance (e.g. `http://localhost:3000`).
- An admin account. Default after fresh install: `admin` / `admin`.
- `curl` and `bundle exec rails console` available (run from the Redmine app directory).
- Database must be the one the running server uses — confirm `config/database.yml`
  `development:` block points to the same database before running console commands.

Replace `http://localhost:3000` and credentials throughout.

**Required before any curl check:** the REST API must be enabled.
Admin → Settings → API tab (`http://localhost:3000/settings?tab=api`) →
tick **"Enable REST web service"** → Save.
Without this every API request returns 401 regardless of key validity.

---

### Check 1 — Setting appears and persists

1. Log in as admin → **Administration → Settings → API** tab
   (`http://localhost:3000/settings?tab=api`).
2. Confirm the field **"API key maximum lifetime (days, 0 = never expires)"** is present.
3. Enter `30`, click **Save**.
4. Reload the page — confirm the field still shows `30`.
5. Set back to `0`, save (restores default for the checks below).

---

### Check 2 — Setting `0` does not break existing keys (regression)

Ensure REST API is enabled (see Prerequisites) and lifetime is set to `0`.

```sh
# Obtain API key from My account → show API key, or via console:
bundle exec rails console
```
```ruby
puts User.find_by_login('admin').api_key   # copy this value, exit console
```
```sh
APIKEY=<paste key>

curl -s -o /dev/null -w "%{http_code}" \
  -H "X-Redmine-API-Key: $APIKEY" \
  http://localhost:3000/users/current.xml
# Expected: 200
```

---

### Check 3 — Expired key is rejected (full curl sequence)

**Step 3a — obtain the API key and token id**

```sh
bundle exec rails console
```
```ruby
user = User.find_by_login('admin')
puts user.api_key      # copy this value
token = user.api_token
puts token.id          # copy this id
puts token.created_on  # confirm timestamp
```

**Step 3b — confirm the key works (lifetime still 0)**

```sh
APIKEY=<paste key from 3a>

curl -s -o /dev/null -w "%{http_code}" \
  -H "X-Redmine-API-Key: $APIKEY" \
  http://localhost:3000/users/current.xml
# Expected: 200
```

**Step 3c — enable expiry: set lifetime to 7 days**

Admin → Settings → API (`http://localhost:3000/settings?tab=api`) →
set **"API key maximum lifetime"** to `7` → Save.

**Step 3d — backdate the token to simulate an expired key**

```sh
bundle exec rails console
```
```ruby
TOKEN_ID = <paste id from 3a>
Token.find(TOKEN_ID).update_columns(created_on: 10.days.ago)
puts Token.find(TOKEN_ID).created_on   # confirm it is now ~10 days ago
```

**Step 3e — confirm the key is now rejected**

```sh
curl -s -o /dev/null -w "%{http_code}" \
  -H "X-Redmine-API-Key: $APIKEY" \
  http://localhost:3000/users/current.xml
# Expected: 401

# Full response to confirm WWW-Authenticate header:
curl -i \
  -H "X-Redmine-API-Key: $APIKEY" \
  http://localhost:3000/users/current.xml
# Expected headers include:
#   HTTP/1.1 401 Unauthorized
#   WWW-Authenticate: Basic realm="Redmine API"
```

**Step 3f — restore the token and confirm recovery**

```sh
bundle exec rails console
```
```ruby
Token.find(TOKEN_ID).update_columns(created_on: Time.now)
```
```sh
curl -s -o /dev/null -w "%{http_code}" \
  -H "X-Redmine-API-Key: $APIKEY" \
  http://localhost:3000/users/current.xml
# Expected: 200
```

**Step 3g — clean up**

Admin → Settings → API → set lifetime back to `0`, save.
