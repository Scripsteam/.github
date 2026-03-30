## Jira Ticket

<!-- Link to the Jira ticket. Format: [SND-XXX](https://scrips-team.atlassian.net/browse/SND-XXX) -->
<!-- If no ticket exists, explain why this PR is being submitted without one. -->

## What Changed

<!-- One paragraph: what this PR does and why. Focus on the "why", not a line-by-line diff summary. -->

## Blast Radius

- [ ] I checked all downstream consumers of modified APIs/contracts
- [ ] I checked for cross-repo references (Scrips.Core, shared NuGet packages, gRPC protos)
- [ ] I checked for analytics/Lexicon event impacts
- [ ] No database schema changes **OR** migration script is included and tested

### Tenant Isolation (if touching data access)

- [ ] All new Dapper queries include tenant filter (Finbuckle does NOT auto-filter raw SQL)
- [ ] No EF `IgnoreQueryFilters()` added without explicit justification
- [ ] N/A - this PR does not touch data access

## Test Evidence

<!-- Paste test output, screenshot, or link to CI run. "Tests pass" alone is not sufficient. -->

```
dotnet test output or summary here
```

- [ ] New/modified code has unit tests
- [ ] Existing tests still pass
- [ ] Integration test coverage for data access changes (if applicable)

## Rollback Strategy

<!-- How would you undo this change if it breaks production? -->
<!-- Example: "Revert this PR" or "Toggle feature flag X" or "kubectl rollout undo deployment/Y" -->

## Checklist

- [ ] PR title follows format: `[SND-XXX] Brief description`
- [ ] No `.Result` or `.Wait()` calls on async methods (use `await`)
- [ ] No hardcoded secrets or connection strings
- [ ] No `#if DEBUG` or commented-out code
- [ ] Build passes locally with zero warnings
