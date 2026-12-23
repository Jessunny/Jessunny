## IT Systems & Support Engineer.
I came up through support, so I'm always thinking about "how do we make this easier to run tomorrow?" Most of what I do is identity, automation, and endpoint management, especially anything that makes onboarding/offboarding, access changes, and device provisioning repeatable and auditable.

These days I work inside FedRAMP and CMMC boundaries, where a lot of off-the-shelf tools aren't allowed, so I end up building what's missing. The full story (what I own, what I've built, and where I've worked) is on my portfolio site.

## What I like to automate
- **Joiners, movers, leavers.** Onboarding, role changes, and offboarding are where access goes wrong, so I want them driven by HR data and Okta groups, not someone remembering a checklist.
- **Anything that waits on a human to notice.** Stale approvals, tickets nobody picked up, accounts that stopped signing in. Nudge first, escalate next, clean up last.
- **Seat and license cleanup.** Idle-seat and last-login reports across Okta, M365, Google Workspace, and SaaS tools, so renewals are based on real usage.
- **Intake.** Turning "hey can someone help with..." in Slack into a real ticket with the right fields, routing, and approvals, without making people fill out a form first.
- **Reporting.** Weekly numbers that post themselves, so nobody builds a spreadsheet by hand on Monday.
- **Config as code.** If I set up a Jira project or an Okta flow more than once, it becomes a script or a manifest so the next one comes out the same.

## What I work with
- **Identity:** Okta (Workflows, SCIM, SAML, auth policies), Entra ID
- **Atlassian:** Jira, JSM, Confluence, Assets, Automation, on Government Cloud
- **Cloud + apps:** GCP (Cloud Run, Cloud Build, Cloud Tasks, Firestore), Slack apps, Node/TypeScript, Python, PowerShell, Bash
- **Endpoint + security:** Kandji, Intune, CrowdStrike, Microsoft 365 GCC

## How I write scripts
- Read-only by default. Anything that changes something has a dry run first.
- Config comes from environment variables, never hardcoded tenants or tokens.
- Every step prints ✓ or ✗, and a failure exits non-zero so nobody has to guess.

## Philosophy
If I ship automation, it should be easy to understand, safe to run, and simple to support. If someone else has to pick it up later, they shouldn't have to decode it first.
