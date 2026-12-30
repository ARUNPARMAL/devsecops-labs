# Step 1: Secure AWS account baseline

> Date: YYYY-MM-DD · Time spent: ~Xh · Cost: $0

## 1. Goal
Set up a fresh AWS account safely before building anything in it: lock the root user, work through a least-privilege user, and get warned before any bill.

## 2. What I did
1. Created the AWS account.
2. Turned on MFA for the root user.
3. Created an admin user (or IAM Identity Center user) for daily work, with MFA.
4. Stopped using root for anything day to day.
5. Set a monthly budget with an email alert.
6. _(optional)_ Turned on CloudTrail for all regions.

_Screenshots in `images/` with account IDs blurred._

## 3. Security choices

| Decision | Why |
|---|---|
| MFA on root | Root can do anything, including closing the account; a password alone isn't enough |
| Separate daily-use user | Limits the damage if day-to-day credentials leak |
| No root access keys | Keys for root are the highest-value thing to steal |
| Budget alert | Catches a leaked key or forgotten resource before it costs money |

## 4. How to verify
- IAM dashboard shows no security warnings for root (MFA on, no access keys).
- `aws sts get-caller-identity` returns the daily user, not root.
- Billing → Budgets shows the alert.

## 5. What broke / what I'd do differently
_Fill in._
