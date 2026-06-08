# Model
Sonnet

# Prompt
I checked manualy that property exists and persists. I run auto tests. and they are green.
  write down instructions how to check 2&3,A curl sequence against a running server:
  create/obtain a token,
     use it successfully, make it expired, then confirm the request is
     now rejected (401/403). Show the exact curl commands and expected
     responses.. Put neccesary steps of verification to ./process/Readme.md file. Redme.md should
  also contain approach, what was done, what is deffered, assumptions and how to verify (i
  mentioned before)

## AI response (trimmed)
● Write(process/Readme.md)
  ⎿  Wrote 197 lines to process/Readme.md
       2 # API Key Maximum Lifetime — Implementation Record
       3 Slice of [Redmine #43881](https://www.redmine.org/issues/43881).
       4 Branch: `feature/my-auth-fix`. Base: Redmine 6.1.2.
       5
       6 ---
       7
       8 ## What was done
       9
      10 Added a global admin setting `rest_api_key_max_lifetime` (integer, days, default `
         0`).
     … +190 lines (ctrl+o to expand)

● process/Readme.md written. It covers:

  - What was done and which files changed
  - Why this approach (dead validity_days path + session_lifetime precedent)
  - Explicitly deferred items (scopes, rate limiting, hashed tokens, last-used)
  - Assumptions
  - How to run the 4 automated tests
  - Check 1: UI field appears and persists
  - Check 2: 0 regression (key still works)
  - Check 3: full curl sequence — obtain key → confirm 200 → set lifetime → backdate token →
  confirm 401 with WWW-Authenticate header → restore → confirm 200 again