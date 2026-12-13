# Warden 1.3.0 beta 6

Notarized by Apple. Everything in beta 5, plus usage-limit alerts that say which app and account hit the limit. The full list is in [the changelog](https://istari-ai.dev/warden/changelog/).

## Agents
- **Limit alerts name the app and account:** "Claude Code in Terminal (Pro, r…@example.com) reached its weekly limit. Back Mon 15 Dec 06:00." Emails are partly hidden unless you turn that off.
- **One alert per account** at its limit, not one per session.
- **Warden's own AI runs** (disk explains, side tasks) never get a handover, show their Claude Code account in Settings, and wait while that account is at its limit.

## Beta

This is a beta: it goes only to Macs with Settings → Privacy → Get beta versions on, and it may be less tested than a release.

- **What to try:** when an agent hits its usage limit, check the alert names the right app and account.
- **Known issues:** if Warden can't tell which account the Claude app uses, the alert says "the Claude app". The pnpm store and simulators don't show a size in the clear list yet.
- **Performance:** the full test suite passes (671 tests).
- **Going back:** turning Get beta versions off keeps this beta until a newer release replaces it. To go back sooner, download the last release from istari-ai.dev/warden.
- **Report a problem:** with what you were doing and `warden status`.
