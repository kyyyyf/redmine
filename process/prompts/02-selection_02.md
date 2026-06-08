# Model
Opus

# Prompt
I'm in progress to agree with slice A (API key expiration). But before start I want you to close gaps you arrisen and give me an implementation map with file:line and mark anything you can't confirm as "unverified".

  1. You marked setting as unverified. Read it:
     - open config/settings.yml. Show exact format of existing duration setting (for example,  session_lifetime) to copy.
     - Find where session_lifetime appears in admin UI settings(the view/partial and the locale key). Cite them.
     - Confirm: is adding rest_api_key_max_lifetime data driven (settings.yml + locale + a form line)  or it needs controller code?
  2. Confirm statement that validity_days is dead for API path: cite every caller of Token.find_token and which "action" values pass validity. Prove the API currently passes none.
  3. Give implementation checklist for Slice A as list of atomic commits with naming of exact files and ones to change.
  4. List exact tests to write: which existing test file, which existing test method to aa for both  unit and integration. Give count, not vague "some tests".

## AI response (trimmed)
I'll close each gap with direct reads. Let me gather everything in parallel.

  Searched for 2 patterns (ctrl+o to expand)

● Let me confirm the view partial detail and how session_lifetime_options is built (to know if a
  setting needs a helper).

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● Let me check the setting_text_field helper and where the REST API setting renders in the admin UI.

  Read 1 file (ctrl+o to expand)

● Bash(echo "===REST API setting view==="; grep -rln "rest_api_enabled" app/views; echo
      "---content---"; cat app/views/settings/_api.html.erb 2>/dev/null; echo "===tok…)
  ⎿  ===REST API setting view===
     app/views/settings/_api.html.erb
     app/views/my/_sidebar.html.erb
     … +60 lines (ctrl+o to expand)

● I now have everything needed. Let me confirm the session_lifetime_options helper format to decide
  select-vs-text-field.

  Read 1 file (ctrl+o to expand)

● All gaps closed. Here is the verified implementation map.

  ---
  Gap 1 — The Setting is data-driven (no controller code)

  Exact format to copy — config/settings.yml:67-75:
  session_lifetime:
    format: int
    default: 0
    security_notifications: 1
  session_timeout:
    format: int
    default: 0
    security_notifications: 1
  So rest_api_key_max_lifetime would be: format: int, default: 0, optionally security_notifications:
  1.

  Admin UI location:
  - View partial: app/views/settings/_authentication.html.erb:50-51 renders setting_select
  :session_lifetime, session_lifetime_options. The REST API toggle lives in a separate partial:
  app/views/settings/_api.html.erb (renders setting_check_box :rest_api_enabled).
  - Options helper: app/helpers/settings_helper.rb:144-153 (session_lifetime_options — builds [label,
  minutes] pairs).
  - Locale key: config/locales/en.yml:503 → setting_session_lifetime: Session maximum lifetime. The
  label key is auto-derived as setting_<name> by setting_label (app/helpers/settings_helper.rb:118).

  Confirmed: fully data-driven. The settings controller is generic — SettingsController#edit just
  calls Setting.set_all_from_params(params[:settings]) (app/controllers/settings_controller.rb:36-39).
  No per-setting controller code. You add: (1) a settings.yml block, (2) a locale line
  setting_rest_api_key_max_lifetime:, (3) one form line in a view.

  One real decision: setting_select requires an options helper (a discrete dropdown like
  session_lifetime). setting_text_field (app/helpers/settings_helper.rb:97-99) needs no helper — a
  plain integer field. For a 2h budget, setting_text_field in _api.html.erb is the lower-effort path
  (no new helper method). [Recommendation, not yet decided by you.] Put it in _api.html.erb since it's
  an API setting, next to rest_api_enabled.

  ---
  Gap 2 — Proof that validity_days is dead for the API path

  Token.find_token(action, key, validity_days=nil) is at app/models/token.rb:113; the validity check
  is line 130 (token.created_on > validity_days.days.ago). Here is every caller and the validity each
  passes:

  ┌──────────────────────┬──────────────────┬───────────────────────┬─────────────────────────────┐
  │        Caller        │      action      │    validity passed    │          file:line          │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ find_active_user →   │                  │                       │                             │
  │ find_user →          │ *                │ passthrough           │ token.rb:96,105             │
  │ find_token (chain)   │                  │                       │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ User.try_to_autologi │ autologin        │ Setting.autologin.to_ │ app/models/user.rb:256      │
  │ n                    │                  │ i                     │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ User.find_by_atom_ke │ feeds            │ none                  │ app/models/user.rb:550      │
  │ y                    │                  │                       │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ User.find_by_api_key │ api              │ none                  │ app/models/user.rb:553-554  │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ account_controller   │ recovery         │ none                  │ account_controller.rb:60    │
  │ recovery             │                  │                       │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ account_controller   │ register         │ none                  │ account_controller.rb:181   │
  │ register             │                  │                       │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ account_controller   │ twofa_session    │ twomind               │ account_controller.rb:254   │
  │ twofa_session        │                  │                       │                             │
  ├──────────────────────┼──────────────────┼───────────────────────┼─────────────────────────────┤
  │ twofa/base           │ twofa_backup_cod │ none                  │ lib/redmine/twofa/base.rb:1 │
  │ backup_code          │ e                │                       │ 13                          │
  └──────────────────────┴──────────────────┴───────────────────────┴─────────────────────────────┘

  Proof for API: User.find_by_api_key(key) (app/models/user.rb:553-555) calls
  Token.find_active_user('api', key) with no third argument → validity_days defaults to nil → the
  check at token.rb:130 (validity_days.nil? || ...) short-circuits to true. Confirmed: the api path
  passes no validity, so the parameter is currently dead for it. (Only autologin and twofa_session
  exercise it.)

  Note on the unit: the setting is in minutes (like session_lifetime), but find_token's validity_days
  is in days (token.rb:130). You either convert minutes→days at the call site, or add a minutes-aware
  check. [unverified design point — flag for your decision; mismatched units is the one subtle trap
  here.]

  ---
  Gap 3 — Implementation checklist (atomic commits)

  Commit 1 — Setting definition + locale (data only)
  - config/settings.yml — add rest_api_key_max_lifetime block (copy session_lifetime format,
  config/settings.yml:67-70).
  - config/locales/en.yml — add setting_rest_api_key_max_lifetime: near line 503.

  Commit 2 — Enforcement logic
  - app/models/user.rb:553-555 — change find_by_api_key to pass the setting through to
  Token.find_active_user('api', key, <validity>), reading Setting.rest_api_key_max_lifetime (mirror
  find_by_atom_key/autologin pattern at user.rb:256). Skip when 0.
  - Possibly touch app/models/token.rb:113-133 only if you need minutes-granularity instead of
  validity_days days. Prefer not to, to keep the diff small.

  Commit 3 — Admin UI line
  - app/views/settings/_api.html.erb — add one <p><%= setting_text_field :rest_api_key_max_lifetime
  %></p> (or setting_select + a new helper in app/helpers/settings_helper.rb if you want a dropdown).

  Commit 4 — Tests (see Gap 4).

  ---
  Gap 4 — Exact tests to write

  Unit: test/unit/token_test.rb — model the new tests on the existing validity pair at lines 121
  (test_find_token_should_return_the_token_with_validity) and 136
  (test_find_token_should_return_nil_with_validity_expired). Write 2 unit tests:
  1. test_find_by_api_key_should_return_nil_when_token_older_than_max_lifetime — set
  Setting.rest_api_key_max_lifetime, create api token with backdated created_on, assert
  User.find_by_api_key returns nil. (Mirrors line 136.)
  2. test_find_by_api_key_should_return_user_within_max_lifetime — fresh token + setting on, assert
  returns the user. (Mirrors line 121.) Add a third (when setting is 0, never expires) if budget
  allows → 2 required, 3 ideal.

  (These belong in token_test.rb if you put logic in find_by_api_key/find_token; if you'd rather test
  at the User level, test/unit/user_test.rb has find_by_api_key coverage — [unverified, I didn't grep
  user_test.rb]. Recommend keeping them in token_test.rb alongside the existing validity tests.)

  Integration: test/integration/api_test/authentication_test.rb — model on the existing api-key tests
  at lines 58-63 (test_api_should_accept_http_basic_auth_using_api_key) and 86-91 (header). Write 2
  integration tests:
  1. test_api_should_deny_expired_api_key — set setting, backdate token created_on, request
  /users/current.xml, assert :unauthorized. (Mirrors the :ok/:unauthorized pattern at lines 86-98.)
  2. test_api_should_accept_api_key_within_max_lifetime — setting on, fresh token, assert :ok.

  Total: 4 tests (2 unit + 2 integration), 5 if you add the "0 = disabled" unit case.

  Why this level: pure server-side gating logic with no new request flow or UI interaction → unit
  proves the lifetime math, integration proves the 401 actually fires through find_current_user. No
  e2e/system test (no browser flow added). Manual confirmation on your installed copy via curl -H
  "X-Redmine-API-Key: <key>" .../users/current.xml after backdating the token in console — appropriate
  as a final smoke check, not a substitute for the 4 automated tests.

  ---
  Residual unverified items: (1) minutes-vs-days unit handling in find_token — your call, it's the
  only subtle trap; (2) whether user_test.rb duplicates api-key coverage you'd want to extend instead;
  (3) exact security_notifications: 1 desirability for this setting. Everything else above is
  read-confirmed.

## My note
WARN: settings in minutes but token validity in days. settings to days.

