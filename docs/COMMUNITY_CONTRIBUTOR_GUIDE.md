# Start contributing to ORBIT

Welcome! ORBIT is built in the open, and contributions from developers with different levels of experience are welcome. You do not need to understand the entire monorepo before making a useful contribution.

ORBIT's engineering rule is **evidence before confidence**: changes should be testable, claims should be traceable, and missing verification must stay visible.

## First 30 minutes

1. Read the [project overview](../README.md) and [current build state](../ORBIT_BUILD_STATE.md).
2. Read [CONTRIBUTING.md](../CONTRIBUTING.md), especially the security and testing rules.
3. Check the repository's [open issues](https://github.com/claudeee617-hue/New-Orbit-/issues) for work that is still available. If an issue is not labelled or its scope is unclear, ask before starting.
4. Set up Node.js 22.12+ and pnpm 10.28.0, then run:

   ```bash
   pnpm install --frozen-lockfile
   pnpm run check
   ```

5. In your first pull request, explain the problem, the smallest useful change, the tests you ran, and anything you could not verify.

## Starter issues

The following scoped tasks are open for community contributors:

- [Windows PowerShell quick-start walkthrough](https://github.com/claudeee617-hue/New-Orbit-/issues/64) — documentation-only first contribution
- [Reproducible WITNESS coverage example](https://github.com/claudeee617-hue/New-Orbit-/issues/65) — CLI documentation and synthetic fixtures
- [GitHub Action fork-PR integration tests](https://github.com/claudeee617-hue/New-Orbit-/issues/66) — deterministic security-focused tests
- [Database migration upgrade tests](https://github.com/claudeee617-hue/New-Orbit-/issues/67) — temporary databases and synthetic records
- [Clean-machine quick-start verification checklist](https://github.com/claudeee617-hue/New-Orbit-/issues/68) — reproducible setup documentation

Please check that an issue is still unassigned/unclaimed and comment before beginning. These are real project tasks, not guaranteed beginner tasks; ask for scope clarification if needed.

## Good ways to contribute

These are contribution areas, not claims that a particular issue is already open. Please open or comment on an issue to agree on scope before implementing a larger change.

| Area | Useful contribution | What a good PR includes |
| --- | --- | --- |
| Documentation | Clarify a confusing setup step or add a reproducible example | Exact commands, expected output, and version assumptions |
| ATLAS | Improve a scanner/parser edge case or add a safe fixture | Small fixture, regression test, and parser boundary notes |
| WITNESS | Improve evidence parsing or report clarity | Explicit handling of absent evidence and tests for malformed input |
| FLARE | Add a supported test-report fixture or adapter case | Fixture provenance, parser tests, and honest limits on reliability claims |
| CAPSULE | Cover another manifest or toolchain edge case | Secret-safe fixture, deterministic output test, and unsupported-case notes |
| FLIGHT RECORDER | Improve recorded telemetry parsing or demo fixtures | Clearly labelled synthetic data, explicit units, bounds, and tests |
| Dashboard | Improve keyboard navigation, responsive behavior, or accessibility | Before/after description and relevant component or browser tests |

## Pull request checklist

- [ ] The change addresses one clearly described issue.
- [ ] Tests cover the changed behavior and relevant failure cases.
- [ ] `pnpm run check` passes, or the PR explains exactly what could not be run.
- [ ] No credentials, private source code, personal data, or real device identifiers are included.
- [ ] Demo or synthetic data is clearly labelled.
- [ ] Documentation and `ORBIT_BUILD_STATE.md` are updated when behavior or project status changes.
- [ ] The PR states known limitations and avoids claims that are not supported by evidence.

## Security and privacy

Do not submit secrets, access tokens, private repository contents, customer information, or unredacted hardware logs. Do not weaken the loopback API boundary, repository isolation, parser limits, read-only MCP boundary, or explicit `NOT_MEASURED` behavior to make a test pass.

For a suspected vulnerability, do not open a public issue with exploit details. Follow [SECURITY.md](../SECURITY.md).

## Need help?

Open a [discussion or issue](https://github.com/claudeee617-hue/New-Orbit-/issues) with:

- what you want to improve;
- what you have inspected so far;
- your proposed smallest change;
- any uncertainty about the package boundary or test strategy.

Please wait for scope confirmation before spending time on a large implementation. Maintainers should make the first contribution approachable and provide review feedback respectfully.

## A note on project status

ORBIT is pre-release. Some modules are prototypes and some capabilities have documented limitations. A merged contribution is not, by itself, proof of adoption, production readiness, security certification, or ecosystem dependency. We will update those claims only when verifiable evidence exists.
