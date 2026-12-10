---
type: practice-note
stale_after: 2027-02-28
---

# Issue Triage Conventions

> Project conventions consumed by `/gvt-dev:triage-issues`. The companion **access
> mechanics** (fetch queries, label names) live in the `bugTracker` block of
> `.gvt-agent.json`.
>
> This is the **flat-label variant** — this repo uses GitHub's default category
> labels (`bug`, `enhancement`, `documentation`, `duplicate`, `question`,
> `wontfix`) plus `triaged`, with **no** `type:`/`priority/`/`area:` scheme.
>
> The commands below use **GitHub Issues via the `gh` CLI**. The section headings
> must stay the same — the skill and analyst locate guidance by heading.

## Types

A single category label per issue, drawn from the existing flat set:

- `bug` — incorrect behavior in shipped functionality.
- `enhancement` — a new feature or improvement request.
- `documentation` — a docs-only gap or fix.
- `question` — a request for information or clarification (doubles as the
  needs-info signal — see Required fields).

Set exactly one category label. Add new categories only if the repo already uses
them — never invent a taxonomy the repo doesn't have.

## Priorities

**This repo has no priority labels.** Don't invent a `priority/*` scheme. When
ordering work, rank by recency and observable impact in discussion rather than a
label — a triaged issue carries no priority field. (If the repo later adopts
priority labels, switch to the structured template.)

## Labels

- category — exactly one of `bug` / `enhancement` / `documentation` / `question`.
- `duplicate` — set on non-canonical members of a duplicate cluster.
- `question` — also used to flag missing info (see Required fields); cleared when
  supplied.
- `wontfix` — set only with explicit approval when an issue is closed as out of scope.
- `triaged` — set **last**, by the skill, when triage is complete.

The triager sets the category label. Reporters may suggest one.

## Required fields

Every triaged issue should have enough to act on: for a `bug`, a reproduction
(steps or a failing case) plus expected vs. actual behavior and the build/version;
for an `enhancement`, a clear statement of the desired outcome and motivation.
Missing the essentials → add the **`question`** label and comment exactly what is
needed. (This repo has no dedicated `needs-info` label; `question` serves that
role — match the `needsInfoLabel` in the `bugTracker` block to it.)

**Cite modules and counts, not `file:line`.** This repo squash-merges and ships
fast, so an issue body that pins exact line numbers decays within *days* — #37's
six pinned lines drifted twice in a single week, and each drift makes a reader
distrust the whole annotation. Pin the parts the argument actually rests on: the
module names and the number of sites. Those survived all three commits that moved
the lines. Re-derive the lines with `grep -n` when the work is taken up.

The same decay hits **symbol** citations, and worse, because they fail silently in
the other direction: #49's own triage correction cited `collectScriptFiles` roughly
one day after it was written, by which point #47/#53 had deleted the function — the
citation still *read* as authoritative. So when triaging, **re-verify an issue's
concrete code citations against the current tree**, including citations added by a
previous triage pass. A `Verified against main @ <sha>` stamp is a claim about a
commit that has usually moved; treat it as a hypothesis and re-check, rather than
as evidence the body is current.

## Splitting

Split when one issue bundles unrelated concerns, or when a single piece of work
spans parts that ship independently. Prefer **sub-issues** (a task-list of
checkboxes referencing new issues) when the parent is a tracking umbrella; prefer
**separate issues** when the parts share no parent. Keep the original as the
canonical/umbrella and move each split-out concern's detail into its own issue.

An open design question inside a ready change ("consider whether …", with no
acceptance criterion) is a split candidate. Move it to its own issue, whose
acceptance criteria ask for a recorded decision, and name that issue as out of
scope in the original. On 2026-12-10, #102 (list family members in the domain
index) was split this way from #103 (whether cross-domain family membership is a
dependency edge).

## Duplicates

Policy: **link, do not auto-close.** For a duplicate cluster, choose the canonical
(usually the oldest with the best detail), add `duplicate` to the others, and
comment `Duplicate of #<canonical>` on each. Close a duplicate only with explicit
per-item approval.

## Dependencies

Express a dependency with a comment on the blocked issue: `Blocked by #<id>`
(optionally `Blocks #<id>` on the other). For umbrellas, list dependencies as a
GitHub task-list under a `Depends on` heading.

A related issue that blocks nothing, such as the same fix in
another repository, goes in the body as a
`Relates to <owner>/<repo>#<N>` line of its own. On 2026-11-29
(#99), the `issue-refs.mjs extract` check of gvt-dev 6.4.0 read
that line as `relates-to`, and read no reference from
`Relates to` in the middle of a line.

## Mutation recipes

The exact commands the triage skill runs to apply **approved** changes. `{id}`,
`{type}`, `{otherTypes}`, `{canonical}`, `{other}`, `{title}`, `{tmpfile}`,
`{triagedLabel}`, `{needsInfoLabel}`, and `{closeReason}` are substituted by the skill. (There are
no `{p}`/`{a}` substitutions — this repo has no priority or area labels.)

When a recipe's set would be empty, omit its --remove-label flag.

{otherTypes} is the set of category labels (`bug`, `enhancement`, `documentation`, `question`), written out in full, with the label being added removed.

- Set category: `gh issue edit {id} --add-label "{type}" --remove-label "{otherTypes}"`
- Edit body (language fix / fill missing info): `gh issue edit {id} --body-file {tmpfile}` — the skill writes the approved new body to `{tmpfile}` first
- Comment: `gh issue comment {id} --body-file {tmpfile}` — the skill writes the comment text to `{tmpfile}` first
- Flag missing info: `gh issue edit {id} --add-label {needsInfoLabel}` (i.e. `question`; pair with a Comment saying what's missing)
- Clear missing-info flag: `gh issue edit {id} --remove-label {needsInfoLabel}`
- Mark duplicate: `gh issue edit {id} --add-label duplicate` then `gh issue comment {id} --body "Duplicate of #{canonical}"`
- Close duplicate (only with approval): `gh issue close {id} --reason "not planned" --comment "Duplicate of #{canonical}"`
- Close as completed or not planned (only with approval): `gh issue close {id} --reason "{closeReason}"` — post the reason first through the Comment recipe; `{closeReason}` is `completed` or `not planned`
- Create split issue: `gh issue create --title "{title}" --body-file {tmpfile} --label "{type}"` — the skill writes the drafted split body to `{tmpfile}` first
- Link dependency: `gh issue comment {id} --body "Blocked by #{other}"`
- Stamp triaged: `gh issue edit {id} --add-label {triagedLabel}`
