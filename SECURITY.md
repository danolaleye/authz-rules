# Security policy

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

- **Preferred:** use GitHub's private reporting. Go to the **Security** tab of this repository and choose **Report a vulnerability**.
- **Or email:** danolaleye@gmail.com, with "authz-rules security" in the subject.

Include what you found, how to reproduce it, and the version or commit you used.

## What happens next

- I'll acknowledge your report within 7 days.
- I'll tell you whether I can reproduce it, and keep you updated until it's fixed.
- Once a fix is released, I'll credit you in the release notes unless you'd rather stay anonymous.

## What counts

- **A vulnerability:** a problem in this repository itself, for example a rule or test fixture that could run untrusted code, or anything in the CI workflow that could be abused.
- **Not a vulnerability, but please open a normal issue:** a rule that misses a bug it should catch (a false negative) or flags safe code (a false positive). Those are bugs in the rules, and public issues help everyone using them.
