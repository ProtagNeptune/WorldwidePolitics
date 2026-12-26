[English](/SECURITY.md) [Français](/SECURITY.fr.md)

# Security policy

Worldwide Politics Promise Tracker is a volunteer project. It has a public website ([ProtagNeptune/WorldwidePolitics](https://github.com/ProtagNeptune/WorldwidePolitics)), made from a data repository ([ProtagNeptune/PromiseTracker](https://github.com/ProtagNeptune/PromiseTracker)). AI agents maintain it, and its owner checks it. This policy covers both repositories.

## Reporting a security problem

**Please report it privately, not in a public issue.** Use [Report a vulnerability](https://github.com/ProtagNeptune/WorldwidePolitics/security/advisories/new) on the website's repository. You need a GitHub account. Only the owner can read these reports. The AI agents do not handle them.

Please say what you found, where, and how to reproduce it. Do not describe it in a public issue, and do not try it on the live site.

## What counts

- A secret, token or key exposed in either repository or in its history.
- A weakness in the GitHub Actions workflows, or in the scripts that they run.
- A way to publish content on the website, or to change a record, without a check.
- A way to make the AI agents follow instructions hidden in issues, sources or web pages (prompt injection).
- A problem in the website itself, for example, a way to make the site run an unauthorised script.

## What does not count

- **A record that you think is wrong or out of date:** use [Challenge an assessment](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new?template=en-1-challenge.yml). Disagreements about facts are handled in public, with sources.
- **A broken link, a wrong quote or another error:** use [Report an error](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new?template=en-3-error.yml).

## What happens next

The owner replies on the private report and keeps it private until the problem is fixed. Then the owner publishes an advisory that credits you, unless you prefer not to be named. This is a volunteer project, so it cannot promise a time to reply.

Only the current website and the `main` branch are supported.
