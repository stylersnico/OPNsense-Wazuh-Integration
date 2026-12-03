# Security audit

Audit of this integration: the syslog listener (`manager/syslog_remote.conf`), the decoder, the rules and the README. Both fixes were checked on the production Wazuh manager with `wazuh-logtest`, before and after the change.

This report lists the findings that are fixed. Each fix is in this repository and runs on the production manager.

## How this audit was done

- **AI**: Claude Opus 5.5 (`claude-opus-5-5`, by Anthropic), working in Claude Code as a single agent. The repository owner set the scope and the rules, and decided what to fix and what to leave open.
- **Effort level** (the Claude Code reasoning effort setting), by pass:

| Pass | When | Effort |
|---|---|---|
| First pass: full static review of the repository | before 30 November 2026 | medium |
| Checks on the running systems, first fixes | 30 November to 3 December (midday) | medium |
| Second, deeper pass; fixes, live checks and this report | 3 December 2026 | max |

- **Method**:
  1. Read the whole repository before drawing any conclusion, one repository at a time.
  2. Keep only findings that are verified, or plausible with a precise scenario. No generic best practice without a shown impact.
  3. For each finding: file and line, severity (critical, high, medium, low), a concrete attack (payload or request where it applies) and the smallest fix.
  4. Where a finding depends on parsing or runtime behaviour, check it against the upstream source code, then reproduce it in a sandbox.
  5. On production systems, use only harmless requests and test files. No exploit was run against them.
  6. Apply the smallest fix and check it before and after. Only fixed findings are published here.

## Summary

| ID | Severity | Finding | Fix |
|---|---|---|---|
| [L1](#l1--the-user-name-could-supply-the-address-of-a-failed-login) | Low | The user name could supply the address of a failed login | `a0a0345` |
| [L2](#l2--a-slow-or-spread-out-brute-force-stayed-under-the-threshold) | Low | A slow or spread-out brute force stayed under the threshold | `0b48274` |

---

## L1 – The user name could supply the address of a failed login

- **Where**: `decoders/opnsense_decoders.xml`
- **Severity**: low

The decoder took the first `' from <address>` of the line. In a web GUI login message, the user name typed in the login form comes before the real address. A user name such as `x' from 10.9.9.7 '` gives the line

```
audit[1234]: /index.php: Web GUI authentication error for 'x' from 10.9.9.7 '' from 203.0.113.5
```

and the decoder took `10.9.9.7` as `srcip`.

**Attack**: a brute force of the web GUI that changes the fake address at each try. Every failure is charged to a different address, so 100603 (5 failures from one address within 5 minutes) never fires, and the alerts point at addresses the attacker chose. This assumes the login form's user name reaches the log as typed, quotes included.

**Fix**: the address is read at the end of the line, which the user name cannot reach.

**Check on the production manager**, the line above in `wazuh-logtest`: `srcip: '10.9.9.7'` before the fix, `srcip: '203.0.113.5'` after it.

---

## L2 – A slow or spread-out brute force stayed under the threshold

- **Where**: `rules/opnsense_rules.xml`
- **Severity**: low

Rule 100603 needs 5 failed logins from the same address within 5 minutes. Four tries every 5 minutes (over 1,100 a day per address), or one try from each of a few addresses, only raised level 5 alerts (100601), never mailed. No rule counted the failures per account.

**Fix**:

- 100604 (level 10): 10 failed logins on the same account within an hour, from any address.
- 100603 and 100604 carry `<options>alert_by_email</options>`: they are mailed even if `email_alert_level` is raised above 10 to cut noise.

**Check on the production manager**, 12 failed logins for `admin` from 12 addresses in one `wazuh-logtest` session:

| Before | After |
|---|---|
| 12 × 100601 | 11 × 100601 and 1 × 100604 |
