---
name: acal-native-verification
description: Verify acal’s experimental EventKit implementation, Go and Swift helper protocol, installed native proof, fixture recovery and Homebrew qualification. Use for contributor testing or review of acal native. Excludes routine calendar management, ordinary production releases and general macOS development.
---

# Verify acal native

Identify the checkout, build and claim under test. The experimental `acal native`
command delegates Calendar access and readback to a bundled Swift helper.
Production commands, history and backend selection remain separate.
Use the [proof runbook](../../../docs/native-proof.md) for executable procedures
and [ownership decision](../../../docs/adr/0003-native-ownership-and-safe-recovery.md)
for design scope. A planned migration feature needs its own evidence.

## Start without Calendar access

Run from the checkout root on macOS with Go, Xcode/Swift and Python 3.
Clear the opt-in for the separate production integration tests in the same shell
as all offline checks. For a regression, reproduce the failure in the closest
fixture before editing behavior. Keep review-only requests read-only.

```sh
unset ACAL_CALENDAR_INTEGRATION
go test -count=1 -v ./internal/nativeproof
go test -count=1 -v ./internal/app -run '^TestNative(LocalErrorsIgnoreProductionConfiguration|RequestCannotPromptInNoInputMode)$'
make native-proof-test
```

Check that each intended test ran. The Go fixtures cover intent before dispatch,
durable results, serialized writers, uncertain helper responses and local usage
errors. The Swift target exercises in-memory EventKit objects, ID compatibility,
dates and alarms, then rejects an unsupported protocol before Calendar access.
These checks cannot establish provider behavior or permission grants.
Run `make verify` for handoff. It includes the Swift target.

## Check packaging when relevant

Use a fresh private directory outside the checkout. The package script needs
a new absolute output path. Keep the executable and helper bundle together.

```sh
work="$(mktemp -d /tmp/acal-proof.XXXXXXXX)"
scripts/package-native-proof.sh --ad-hoc "$work/build"
(cd "$work/build" && shasum -a 256 -c SHA256SUMS)
python3 scripts/native-proof-formula.py --package-dir "$work/build" > "$work/acal-native-proof.rb"
ruby -c "$work/acal-native-proof.rb"
```

Extract the matching archive into a new directory as described in the runbook.
Check signatures, `bin/acal version`, `bin/acal native --help` and
`BUILD-INFO.json` against the intended revision, dirty state and source hash.
Record separate arm64 and amd64 checksums. Only claim execution on architectures
actually exercised. Rendering a formula leaves installation untested.

The [Homebrew decision](../../../docs/adr/0005-homebrew-without-notarization.md)
uses an ad-hoc-signed binary formula exposing `acal-native-proof`. Keep production
`acal` intact. Never reset privacy grants, strip quarantine or disable Gatekeeper.
The formula's own `brew test` checks version and invalid-protocol rejection
without Calendar access. The lifecycle harness installs and upgrades **and writes
Calendar data**. It needs authorization for both, two builds with different
helper bytes, and before/after formula inventory and production binary checks.

## Live proof only within authorization

Verification alone grants no live access. Check scope for reads, interactive
consent and disposable writes including cleanup separately. Only explicit
`native setup --request-access` may prompt. Never combine it with `--no-input`.
Both smoke harnesses require existing Full Calendar Access. The
`--allow-calendar-writes` flag alone grants no permission.

- Use the installed public command and the [fixture procedure](../../../docs/native-proof.md#discover-and-complete-the-fixture-workflow).
  Select an exact authorized writable calendar ID. The smoke harness's
  `--local` requires exactly one writable local calendar. CalDAV alone cannot
  establish iCloud identity.
- Use one timed independent event and a fresh absolute `--state-dir`. Keep its
  token, URL and notes markers intact. Change one thing at a time and consume
  the latest returned `data.id`. Exclude recurring and detached occurrences,
  all-day writes and invitations. Use whole-second RFC3339 instants with offsets.
- Verify native readback after edits. For reminders distinguish replacement,
  `--before 0` at start and `--clear`. Delete only the exact owned fixture,
  then confirm `NOT_FOUND` by ID. Never delete a calendar or match by title.

## Interpret results before retrying

Capture exit status, stdout and stderr separately. Local CLI usage errors return
JSON on stderr with exit 2. A helper rejection, including `INVALID_USAGE` for
an out-of-range list limit, returns JSON on stdout with exit 6.
Check the helper's `acal-native-proof-v1` protocol,
request ID and outcome when provided. Exit 6 alone cannot establish whether a
write started. A timeout cannot roll back a write.

| Outcome | What the evidence supports |
| --- | --- |
| `verified` | Local EventKit readback matched. Remote sync remains unproven. |
| `rejected` | No native mutation started for this request. Inspect the error. |
| `applied_unverified` | Save or delete returned but readback or durable recording was incomplete. |
| `unknown` or intent without result | The operation may have changed Calendar. |

For either uncertain case, stop. Preserve private state, request records and
fixture manifest. Never automatically repeat a write or use production undo.
Inspect only within authorized scope using exact IDs or bounded reads of the
original calendar. Lists filter by start time in a half-open interval. A
truncated list cannot prove absence. Public list and show results omit the
ownership URL and notes. Even a unique title and time cannot establish
ownership after an interrupted add. If identity or ownership remains unclear,
report unresolved cleanup and retain the evidence.

Report tested build, OS/build, architecture, launcher, permission state,
provider evidence, outcomes and cleanup as applicable. Keep evidence outside
the checkout and redact private identifiers and event content. Separate local
fixture results from stable macOS, provider and distribution qualification.
