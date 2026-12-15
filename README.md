# cr-action-bench

Throwaway: Claude Code Action review test on public benchmark PRs.

Each case is two branches with no upstream history: `base/<case>` (one commit, the base tree) and `pr/<case>` (one commit on top, the head tree). The code is public open-source code from cal.com, discourse, grafana, keycloak and sentry; each upstream `.github/` folder is removed and replaced by one review workflow.
