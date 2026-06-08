# Model
Opus

# Prompt
Git repo of 6.1.2 here in the directory and new branch feature/my-auth-fix is created. Do not check it.  

I do not have knowledge on Ruby or Redmine internals. Read  #43881 at https://www.redmine.org/issues/43881 (webfetch?). It asks for 3 things: token expiration, scopes, and rate limiting. In current directory there is a checkout of 6.1.2 Redmine. 

Discover and report the following with exact file:line citations for every:
- How API authentication works today. Where is an incoming API key validated. Search how API key is read from the request and how user is looked up.
- How (model) API key is stored - table name(s), columns, etc.
- Where session vs API-key vs HTTP-basic auth are each enforced.
- Already existed test files that handles token/auth behavior, test framework, tests and how to run them.
Output factual map only. Do not propose soluttion yet. If you are unsure put "_unferified_" sign - not guessing.

## AI response (trimmed)
● I'll research this systematically. Let me start by fetching the issue and exploring the codebase in
  parallel.

  Listed 1 directory (ctrl+o to expand)

● Let me fetch the issue and explore key files in parallel.

● Fetch(https://www.redmine.org/issues/43881)
  ⎿  Received 29.4KB (200 OK)

  Listed 1 directory (ctrl+o to expand)

● Now let me dig into the authentication enforcement layer.

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● Now let me see the API request detection helpers and the api_key_from_request/accept_api_auth?
  methods.

  Read 1 file (ctrl+o to expand)

● Now let me look at accept_api_auth?, the User model's API key methods, and how the API key is
  stored.

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● Now the DB schema for tokens and how accept_api_auth gates work. Let me check the schema and the
  request authorization gate (line 293).

  Read 1 file, listed 1 directory (ctrl+o to expand)

● Let me look at the full require_login method and find the test files for auth.

  Read 1 file, listed 1 directory (ctrl+o to expand)

● Let me read the key test files and the running-tests doc, plus the token fixtures.

  Read 1 file (ctrl+o to expand)

● Let me check the test base class, the token fixtures, token_test.rb, and the RUNNING_TESTS doc.

● Bash(echo "===api_test base + credentials helper==="; grep -rn "class Base\|def credentials\|module
      ApiTest" test/integration/api_test/api_test.rb test/test_helper.r…)
  ⎿  ===api_test base + credentials helper===
     test/test_helper.rb:428:    def credentials(user, password=nil)
     test/test_helper.rb:433:  module ApiTest
     … +46 lines (ctrl+o to expand)

  Read 1 file (ctrl+o to expand)

● Let me confirm absence of rate-limiting/scopes and check the token_test.rb coverage.

  Searched for 1 pattern (ctrl+o to expand)

● The grep matched minified JS. Let me scope it to relevant directories only.

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● Let me look at the oauth_scope permission enforcement and doorkeeper scope config.

  Read 1 file, listed 1 directory (ctrl+o to expand)

● Let me check how OAuth scopes map to permissions (role.allowed_to? with scope) to be precise about
  the existing scope mechanism.

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● I have a complete factual picture. Here is the map.

  ---
  Factual Map: API Authentication in Redmine 6.1.2

  1. How API authentication works today

  Entry point — every request

  app/controllers/application_controller.rb:102-108 — user_setup runs per request (it's a
  before_action registered elsewhere) and sets User.current = find_current_user.

  Central auth method: find_current_user

  app/controllers/application_controller.rb:112-173. Logic, in order:

  1. Non-API requests (app/controllers/application_controller.rb:114-129): tries existing session
  (session[:user_id], line 115-122), then autologin cookie (line 123), then Atom key for format=atom
  GET requests (line 125-127).
  2. API auth is only attempted if user.nil? && Setting.rest_api_enabled? && accept_api_auth?
  (app/controllers/application_controller.rb:130). Inside that block, in priority order:
    - API key from request (line 131-133): key = api_key_from_request → User.find_by_api_key(key).
    - OAuth / Doorkeeper (line 134-141): Doorkeeper.authenticate(request); sets user.oauth_scope from
  access_token.scopes.
    - HTTP Basic (line 142-158): triggered when request.authorization matches /\ABasic /i. Tries
  User.try_to_login(username, password); if that user has twofa_active? it is rejected with 401 (line
  147-150); otherwise falls back to treating the username as an API key:
  User.find_by_api_key(username) (line 152).
  3. Admin user-switch via X-Redmine-Switch-User header (line 160-168).

  Where the API key is read from the request

  app/controllers/application_controller.rb:728-734 — api_key_from_request:
  - params[:key] (query/body param), else
  - request.headers["X-Redmine-API-Key"].

  (HTTP Basic is a separate, third path — the key passed as the basic-auth username, line 152.)

  How the user is looked up from a key

  - app/models/user.rb:553-555 — User.find_by_api_key(key) → Token.find_active_user('api', key).
  - app/models/token.rb:99-103 — Token.find_active_user(action, key) → find_user → find_token, then
  returns the user only if user.active?.
  - app/models/token.rb:118-133 — Token.find_token: validates key matches /\A[a-z0-9]+\z/i, looks up
  Token.find_by(action:, value:), re-checks action, uses ActiveSupport::SecurityUtils.secure_compare
  for constant-time comparison, requires a user, and optionally checks validity_days. For the api
  action, no validity_days is passed → API keys never expire (consistent with the validity_time: nil
  config below).

  What gates whether API auth is even attempted

  - app/controllers/application_controller.rb:723-725 — api_request? is true only when params[:format]
  is xml or json.
  - app/controllers/application_controller.rb:646-655 — accept_api_auth / accept_api_auth?:
  per-controller class attribute (accept_api_auth_actions, declared at line 37). A controller action
  only accepts API auth if it's listed via the accept_api_auth macro.
  - Setting.rest_api_enabled? is the global on/off switch (line 130, 293).

  ---
  2. How the API key is stored (model & DB)

  There is no dedicated API-key column. The API key is a Token row with action = 'api'.

  Token model

  app/models/token.rb:
  - belongs_to :user (line 21).
  - Action registry (line 38-46). The api action: add_action :api, max_instances: 1, validity_time:
  nil (app/models/token.rb:48) — max 1 API token per user, never expires.
  - value generated by Token.generate_token_value → Redmine::Utils.random_hex(20) → 40-char hex string
  (app/models/token.rb:155-157).
  - before_create :delete_previous_tokens, :generate_new_token (line 28); for api (max_instances 1)
  any previous token for that user+action is deleted (app/models/token.rb:186-200).

  User ↔ token associations

  app/models/user.rb:
  - has_one :api_token, -> { where "...action='api'" }, class_name: 'Token' (line 102).
  - has_one :atom_token, ... action='feeds' (line 101).
  - User#api_key lazily creates the api token if absent and returns its value
  (app/models/user.rb:443-448).

  Table schema

  db/schema.rb:549-557 — tokens table:

  ┌────────────┬──────────────────────────────────┬───────────────────────────────┐
  │   column   │               type               │             notes             │
  ├────────────┼──────────────────────────────────┼───────────────────────────────┤
  │ user_id    │ integer, default 0, not null     │ index index_tokens_on_user_id │
  ├────────────┼──────────────────────────────────┼───────────────────────────────┤
  │ action     │ string(30), default "", not null │                               │
  ├────────────┼──────────────────────────────────┼───────────────────────────────┤
  │ value      │ string(40), default "", not null │ unique index tokens_value     │
  ├────────────┼──────────────────────────────────┼───────────────────────────────┤
  │ created_on │ datetime, not null               │                               │
  ├────────────┼──────────────────────────────────┼───────────────────────────────┤
  │ updated_on │ datetime                         │                               │
  └────────────┴──────────────────────────────────┴───────────────────────────────┘

  All token types (api, feeds, session, autologin, recovery, register, twofa_backup_code) share this
  single tokens table, discriminated by the action column. There are no columns for expiration, scope,
  name/label, last-used, or rate-limit state. [verified]

  ---
  3. Where session vs API-key vs HTTP-Basic auth are each enforced

  All three are enforced in the single method find_current_user
  (app/controllers/application_controller.rb:112-173):

  - Session auth: app/controllers/application_controller.rb:115-122 — only in the unless api_request?
  branch, i.e. session is NOT accepted for .xml/.json API requests. Session validity also checked by
  session_expiration (line 76-85) and User.verify_session_token (app/models/user.rb:478-497). Session
  tokens are themselves Token rows with action='session' (app/models/user.rb:451-453).
  - API-key auth: app/controllers/application_controller.rb:131-133 (param/header) — inside the
  Setting.rest_api_enabled? && accept_api_auth? block.
  - HTTP-Basic auth: app/controllers/application_controller.rb:142-158 — also inside the same API
  block. Two sub-modes: username+password (blocked if 2FA active, line 147-150) and
  API-key-as-username (line 152).
  - OAuth (Doorkeeper): app/controllers/application_controller.rb:134-141, also in the API block.

  Note: API-key, HTTP-Basic, and OAuth are all gated by api_request? indirectly — they only run when
  accept_api_auth? is true and the session branch didn't already set a user. The unauthorized response
  for API format is at app/controllers/application_controller.rb:292-298 (returns 401 with
  WWW-Authenticate: Basic realm="Redmine API" if rest_api enabled, else 403).

  ---
  4. Existing tests for token/auth behavior

  Framework

  - Minitest (Rails default), with mocha for mocking (ApplicationController.any_instance.expects(...),
  e.g. test/integration/api_test/authentication_test.rb:101), fixtures, and assert_select.
  - Base classes: Redmine::ApiTest::Base < Redmine::IntegrationTest (test/test_helper.rb:437).
  setup/teardown toggle Setting.rest_api_enabled (line 438-444). The credentials(user, password)
  helper builds HTTP Basic headers (test/test_helper.rb:428-430).

  Relevant test files

  - test/integration/api_test/authentication_test.rb — the primary auth-behavior suite (165 lines).
  Covers: deny without credentials; HTTP Basic with username/password (right/wrong); deny basic when
  2FA active (line 49-56); API key via HTTP Basic (line 58-70); API key as ?key= param (line 72-84);
  API key as X-Redmine-API-Key header (line 86-98); basic-vs-non-basic auth triggering (line 100-110);
  invalid UTF-8 (line 112-118); API requests not using session (line 120-128); admin switch-user
  header (line 131-163).
  - test/unit/token_test.rb — Token model unit tests: test_create and !expired? (line 27-31), removing
  existing tokens (line 34), keep-last-10 for session/autologin (line 43), destroy_expired does NOT
  destroy session/feeds/api tokens (line 58-66), destroys expired tokens (line 70-90),
  find_active_user returns user / nil for locked user (line 94-102), find_user / find_token variants
  incl. validity (line 105-141).
  - test/integration/api_test/disabled_rest_api_test.rb — behavior when REST API is off.
  - test/fixtures/tokens.yml — only seeds register and recovery tokens (no api/session fixtures; tests
  create those inline).
  - test/system/oauth_provider_test.rb — OAuth provider (Doorkeeper) system tests.

  How to run them (doc/RUNNING_TESTS)

  - Full suite: rake test.
  - Parallel: PARALLEL_WORKERS=8 rake test.
  - Single file: ruby test/unit/issue_test.rb; single test: ruby test/unit/issue_test.rb -n
  test_create.
  - Requires configured development + test databases (bundle install with test deps; remove
  .bundle/config if installed without them).

  ---
  5. Status of the three requested features in the current codebase

  - Token expiration: API tokens explicitly never expire — add_action :api, ..., validity_time: nil
  (app/models/token.rb:48); destroy_expired skips them (test/unit/token_test.rb:58). No expiry column
  exists. [verified]
  - Scopes: No scope mechanism exists for API keys. A scope mechanism does exist for OAuth only via
  Doorkeeper: user.oauth_scope (app/models/user.rb:115, set at application_controller.rb:138) is
  consulted in User#admin? (user.rb:739) and threaded into Role#allowed_to?(action, scope) →
  allowed_permissions(scope) which intersects role permissions with the scope
  (app/models/role.rb:204-310). The config/initializers/doorkeeper.rb exists but I found no explicit
  scope list defined in it (line 4 begins Doorkeeper.configure; no default_scopes/optional_scopes
  lines matched). [unverified — I did not read the full doorkeeper.rb; only grepped for "scope"]
  - Rate limiting: No rate-limiting code exists — no rack-attack, no throttle, no HTTP 429 handling in
  app/controllers, lib/redmine, config, or Gemfile. [verified within those paths]

  I have not proposed any solution per your instruction.


## My note
