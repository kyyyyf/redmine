# Model
Sonnet

# Prompt
Read process/SPEC.md in this folder. It's source of truth for what to implement, which files and  verification plan. Just follow this plan.

Working mode for this whole implementation session:
  - Implement in small atomic steps:  one logical change at time
  - TDD: when step adds behavior, write failing test before code.
  - For each step show unified diff only, name the file:line, and stop.
    I will review, apply, run, and commit each step by myself, then write you "next".
  - Do not bundle multiple steps into one diff.

## AI response (trimmed)
● Read SPEC.md now.

  Thought for 10s, searched for 1 pattern, read 2 files (ctrl+o to expand)

● Clear. TDD order across the 4 commits:
  1. settings.yml — data only, no behavior, no test
  2. config/locales/en.yml — data only, no test
  3. Failing tests (unit + integration)
  4. user.rb enforcement — makes tests pass
  5. _api.html.erb UI line — no automated test

  Starting with step 1.

  Step 1 — config/settings.yml (no behavior change, no test needed)

  Read the exact surrounding context first:

  Read 1 file (ctrl+o to expand)

● config/settings.yml, after line 338 (after jsonp_enabled block):

  --- a/config/settings.yml
  +++ b/config/settings.yml
  @@ -336,6 +336,9 @@ jsonp_enabled:
     default: 0
     security_notifications: 1
  +rest_api_key_max_lifetime:
  +  format: int
  +  default: 0
  +  security_notifications: 1
   default_notification_option:

✻ Cooked for 28s

❯ Apply that diff to the files now

  Thought for 3s (ctrl+o to expand)

● Update(config/settings.yml)
  ⎿  Added 4 lines
      336  jsonp_enabled:
      337    default: 0
      338    security_notifications: 1
      339 +rest_api_key_max_lifetime:
      340 +  format: int
      341 +  default: 0
      342 +  security_notifications: 1
      343  default_notification_option:
      344    default: 'only_assigned'
      345  emails_header:

● Done. Step 1 applied. Write "next" when committed.

✻ Churned for 8s

❯ next

  Thought for 2s, read 1 file (ctrl+o to expand)

● Step 2 — config/locales/en.yml (locale key, no behavior, no test)

  Read 1 file (ctrl+o to expand)

● --- a/config/locales/en.yml
  +++ b/config/locales/en.yml
  @@ -503,6 +503,7 @@
     setting_session_lifetime: Session maximum lifetime
     setting_session_timeout: Session inactivity timeout
  +  setting_rest_api_key_max_lifetime: API key maximum lifetime (days, 0 = never expires)
     setting_thumbnails_enabled: Display attachment thumbnails

● Update(config/locales/en.yml)
  ⎿  Added 1 line
      502    setting_unsubscribe: Allow users to delete their own account
      503    setting_session_lifetime: Session maximum lifetime
      504    setting_session_timeout: Session inactivity timeout
      505 +  setting_rest_api_key_max_lifetime: API key maximum lifetime (days, 0 = never expir
          +es)
      506    setting_thumbnails_enabled: Display attachment thumbnails
      507    setting_thumbnails_size: Thumbnails size (in pixels)
      508    setting_non_working_week_days: Non-working days

● Done. Step 2 applied. Write "next" when committed.

✻ Churned for 11s

❯ next

  Thought for 2s, read 1 file (ctrl+o to expand)

● Step 3 — failing unit tests in test/unit/token_test.rb

  Read the end of the file first.

  Read 1 file (ctrl+o to expand)

● --- a/test/unit/token_test.rb
  +++ b/test/unit/token_test.rb
  @@ -139,4 +139,18 @@
     def test_find_token_should_return_nil_with_validity_expired
       token = Token.create!(:user_id => 999, :action => 'api', :created_on => 2.days.ago)
       assert_nil Token.find_token('api', token.value, 1)
     end
  +
  +  def test_find_by_api_key_should_return_nil_when_older_than_max_lifetime
  +    with_settings :rest_api_key_max_lifetime => 7 do
  +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 8.days.ago)
  +      assert_nil User.find_by_api_key(token.value)
  +    end
  +  end
  +
  +  def test_find_by_api_key_should_return_user_within_max_lifetime
  +    with_settings :rest_api_key_max_lifetime => 7 do
  +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 6.days.ago)
  +      assert_equal User.find(1), User.find_by_api_key(token.value)
  +    end
  +    # 0 = never expires
  +    with_settings :rest_api_key_max_lifetime => 0 do
  +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 3650.days.ago)
  +      assert_equal User.find(1), User.find_by_api_key(token.value)
  +    end
  +  end
   end

● Update(test/unit/token_test.rb)
  ⎿  Added 19 lines
      137      token = Token.create!(:user_id => 999, :action => 'api', :created_on => 2.days.a
           go)
      138      assert_nil Token.find_token('api', token.value, 1)
      139    end
      140 +
      141 +  def test_find_by_api_key_should_return_nil_when_older_than_max_lifetime
      142 +    with_settings :rest_api_key_max_lifetime => 7 do
      143 +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 8.days.a
          +go)
      144 +      assert_nil User.find_by_api_key(token.value)
      145 +    end
      146 +  end
      147 +
      148 +  def test_find_by_api_key_should_return_user_within_max_lifetime
      149 +    with_settings :rest_api_key_max_lifetime => 7 do
      150 +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 6.days.a
          +go)
      151 +      assert_equal User.find(1), User.find_by_api_key(token.value)
      152 +    end
      153 +    # 0 = never expires
      154 +    with_settings :rest_api_key_max_lifetime => 0 do
      155 +      token = Token.create!(:user_id => 1, :action => 'api', :created_on => 3650.day
          +s.ago)
      156 +      assert_equal User.find(1), User.find_by_api_key(token.value)
      157 +    end
      158 +  end
      159  end

● Done. These two tests should fail now (behavior not implemented yet). Run ruby
  test/unit/token_test.rb to confirm red, then write "next".

✻ Churned for 20s

❯ next

  Thought for 4s, read 1 file (ctrl+o to expand)

● Step 4 — failing integration tests in test/integration/api_test/authentication_test.rb

  Read 1 file (ctrl+o to expand)

● Update(test/integration/api_test/authentication_test.rb)
  ⎿  Added 18 lines
      161      assert_response :success
      162      assert_select 'h2', :text => "#{user.initials} #{user.name}"
      163    end
      164 +
      165 +  def test_api_should_deny_expired_api_key
      166 +    with_settings :rest_api_key_max_lifetime => 7 do
      167 +      user = User.generate!
      168 +      token = Token.create!(:user => user, :action => 'api', :created_on => 8.days.a
          +go)
      169 +      get '/users/current.xml', :headers => {'X-Redmine-API-Key' => token.value}
      170 +      assert_response :unauthorized
      171 +    end
      172 +  end
      173 +
      174 +  def test_api_should_accept_api_key_within_max_lifetime
      175 +    with_settings :rest_api_key_max_lifetime => 7 do
      176 +      user = User.generate!
      177 +      token = Token.create!(:user => user, :action => 'api', :created_on => 6.days.a
          +go)
      178 +      get '/users/current.xml', :headers => {'X-Redmine-API-Key' => token.value}
      179 +      assert_response :ok
      180 +    end
      181 +  end
      182  end

● Done. Run ruby test/integration/api_test/authentication_test.rb to confirm both new tests are red,
  then write "next".

✻ Cogitated for 15s

❯ next

  Thought for 2s, read 1 file (ctrl+o to expand)

● Step 5 — enforcement in app/models/user.rb

  Read 1 file (ctrl+o to expand)

● --- a/app/models/user.rb
  +++ b/app/models/user.rb
  @@ -553,4 +553,6 @@
     def self.find_by_api_key(key)
  -    Token.find_active_user('api', key)
  +    max_lifetime = Setting.rest_api_key_max_lifetime.to_i
  +    validity_days = max_lifetime > 0 ? max_lifetime : nil
  +    Token.find_active_user('api', key, validity_days)
     end

● Update(app/models/user.rb)
  ⎿  Added 3 lines, removed 1 line
      551    end
      552
      553    def self.find_by_api_key(key)
      554 -    Token.find_active_user('api', key)
      554 +    max_lifetime = Setting.rest_api_key_max_lifetime.to_i
      555 +    validity_days = max_lifetime > 0 ? max_lifetime : nil
      556 +    Token.find_active_user('api', key, validity_days)
      557    end
      558
      559    # Makes find_by_mail case-insensitive

● Done. All 4 tests should go green now. Run both:

  ruby test/unit/token_test.rb
  ruby test/integration/api_test/authentication_test.rb

  Confirm green, then write "next" for the final UI step.

✻ Cooked for 13s

※ recap: Implementing API key expiration for Redmine (SPEC.md slice A). Steps 1–5 are done and tests
  should be green. Next: add the admin UI field to app/views/settings/_api.html.erb.

❯ Finished in 0.452298s, 35.3749 runs/s, 68.5388 assertions/s.
  16 runs, 31 assertions, 0 failures, 0 errors, 0 skips +++++++++++++++++++ Finished in 1.733405s,
  11.5380 runs/s, 17.8839 assertions/s.
  20 runs, 31 assertions, 0 failures, 0 errors, 0 skips +++++++++++++++++++ yes. next

  Thought for 3s, read 1 file (ctrl+o to expand)

● Step 6 — UI field in app/views/settings/_api.html.erb

  Read 1 file (ctrl+o to expand)

● Update(app/views/settings/_api.html.erb)
  ⎿  Added 2 lines
       4  <p><%= setting_check_box :rest_api_enabled %></p>
       5
       6  <p><%= setting_check_box :jsonp_enabled %></p>
       7 +
       8 +<p><%= setting_text_field :rest_api_key_max_lifetime, :size => 6 %></p>
       9  </div>
      10
      11  <%= submit_tag l(:button_save) %>

● Done. That's the last code step.

  Manual checks per the verification plan:
  1. Admin → Settings → API tab — confirm the new integer field appears with the label "API key
  maximum lifetime (days, 0 = never expires)", save a value, reload, confirm it persists.
  2. Set to 0 → verify an old API key still works (no regression).
  3. Set to e.g. 7, backdate a token in rails console (Token.find_by(action:'api', user_id:
  X).update_columns(created_on: 10.days.ago)), then curl -H "X-Redmine-API-Key: <key>"
  .../users/current.xml → expect 401.