<!-- SPDX-License-Identifier: Apache-2.0 -->
# Magpie usage-data submission

Thanks for volunteering token-economics data. This PR feeds the observed
ranges in Apache Magpie's
[mode-economics page](https://github.com/apache/magpie/blob/main/docs/mode-economics.md).
Submissions are voluntary and opt-in. Fill in the sections below, then
delete this comment block and any row placeholders you did not use.

## Submission metadata

| Field | Value |
|---|---|
| Upstream repository (public) | `<owner/name>` |
| Model / model-class | e.g. `mid-tier` · `claude-sonnet-*` · `llama-3.1-70b` |
| Reporting period | single session · week of `YYYY-MM-DD` |
| Magpie version / snapshot | `<lock ref or date>` |

## Per-skill token usage

| Skill | Invocations | Input tokens | Output tokens |
|---|---|---|---|
| `<skill-name>` | 0 | 0 | 0 |

## Theoretical cost calculation

- Per-token rate basis (source + date): `<e.g. published $/1M tokens on YYYY-MM-DD>`
- Calculation: `(input + output tokens) × rate = <theoretical estimate>`
- This is a theoretical figure at published rates, **not** an actual bill.

## Privacy checklist (required — all must be ticked)

- [ ] The payload contains **no personal information** (names, handles, emails, or other identifiers for me or any contributor).
- [ ] The payload contains **no subscription, plan, seat, quota, or billing information**.
- [ ] The data is aggregate token counts and public repository metadata only.
- [ ] I understand this PR is opened from **my own GitHub account**, which is attached as its author (inherent to any PR), and I accept that disclosure.
