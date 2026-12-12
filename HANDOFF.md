# Skill Forge maintenance state

## Version 0.4.3

[PR #9](https://github.com/HarryBurd33/skill-forge/pull/9) tightened metadata parsing. This patch ships those checks in the installer and source archives. The portable prompt is regenerated from the same sources. The interview procedure and evaluation assumptions are unchanged. Use the published checksums to verify the three archives.

## Previous release

Version 0.4.2 adds the validated optional evaluation-resource helper. Core interview behavior and prior v0.4.1 functionality remain preserved. See [validation](evals/v0.4.2/REPORT.md), [PR #6](https://github.com/HarryBurd33/skill-forge/pull/6) and [release v0.4.2](https://github.com/HarryBurd33/skill-forge/releases/tag/v0.4.2).

The canonical and managed installed skill share tree hash f4cf8b9b2598b20e46ccda8a99441704172860546115c7cc0d29722a93018a3e. A verified private v0.4.1 snapshot supports guarded rollback. The local 76-test run passed with one Windows-only skip; all six hosted platform configurations passed on the reviewed source. Metadata, links, portable generation and four clean filesystem installations passed.

Release assets are the complete skill ZIP, portable ZIP, source ZIP and SHA256SUMS.txt. The release record identifies its source commit and final public-download checks; the tag is the immutable source reference. Do not replace an already published package silently.

The [future-session plan](docs/FUTURE-VALIDATION-PLAN.md) covers supported same-chat handoff, production access capture, native Office/cloud round trips, generated GitHub execution and model/allowance calibration. Missing capture remains inconclusive; no background work is scheduled.

The [2026-11-11 session results](docs/FUTURE-VALIDATION-RESULTS-2026-11-11.md) record executed follow-up coverage and remaining infrastructure prerequisites. Skill runtime and v0.4.2 release archives remain unchanged.
