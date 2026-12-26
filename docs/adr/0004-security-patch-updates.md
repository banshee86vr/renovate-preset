# 0004: Allow patch updates for security fixes

- Status: Accepted
- Date: 2026-12-26

## Context

Dependabot security PRs are disabled in every `banshee86vr` repo, so Renovate is the only source of security fixes. The presets disable patch updates, and that rule also dropped security fixes released as a patch.

## Decision

`default.json` and `with-socialgouv.json` set `vulnerabilityAlerts.enabled: true`. Renovate forces this setting on updates that fix a GitHub vulnerability alert, so it wins over the patch rule. Ordinary patch updates stay disabled.

## Alternatives considered

- Keep excluding every patch: vulnerable versions stay in place until a minor or major release.
- Enable all patch updates: brings back the patch noise the preset removes.

## Consequences

- Security fixes automerge under the same conditions as other updates. Repos that use `no-tests.json` merge them without waiting for checks.
- The setting also wins over `enabled: false` rules in consumer repos, for example the `effect` and `postgres` rules in `krabbx`. A security fix for those packages opens a PR.
- It needs Dependabot alerts turned on in the repo. The alerts are only the data source, and Dependabot opens no PRs.
