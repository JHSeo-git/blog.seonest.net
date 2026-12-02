---
name: reviewing-blog-post
description: 'Use to review or critique a blog post draft against writing principles. Default mode auto-edits the file with a diff. Switches to review-only mode when the user explicitly asks for feedback without edits ("review only", "리뷰만", "자동수정 말고", "feedback only", etc.).'
---

# Reviewing a Blog Post

Audits a draft against the same principles used by `writing-blog-post`. The
default behavior edits the file in place. Review-only mode reports findings
without editing.

## 1. Choose the mode

Auto-fix is the default. Switch to **review-only** if the invocation contains
any of these explicit signals:

- English: "review only", "feedback only", "don't edit", "no auto-fix",
  "just review".
- Korean: "리뷰만", "검토만", "자동수정 말고", "수정하지 말고",
  "고치지 말고".

Announce the chosen mode in one line before doing any work:

> "auto-fix mode — I will edit the file in place. Ask for review-only if you
> just want feedback."

## 2. Identify the target

- If a file path was passed, use it.
- Otherwise, list candidates from `git status` and recent edits to
  `app/(blog)/<slug>/page.mdx` and `app/(notes)/<slug>/page.mdx`.
  Ask the user to pick one. Skip `_`-prefixed folders unless explicitly targeted.

## 3. Load the principles

Read `.agents/references/writing-principles.md` — it covers voice, structure,
sources, analogy, readability, and anti-patterns in one file.

For a Korean draft, load the user-scoped `natural-korean` skill. Read
`TELLS.md` beside its `SKILL.md` for detection criteria, and use "How Korean
carries a thought" in `SKILL.md` as the target for suggested rewrites.
The adjudication and auto-fix rules below decide what changes.

## 4. Apply the rule set

Run the pass through adversarial subagents, then adjudicate their findings
in the main agent.

### Adversarial subagent pass

- Dispatch two or more read-only subagents in parallel, each with a distinct
  lens — for example, one hunting 직역 against `natural-korean`'s
  `TELLS.md`, one reading aloud for rhythm, register consistency, and
  repetition. Add lenses when the draft warrants them.
- When the post describes a product's behavior or quotes a source, add a
  source lens: that subagent opens the current primary source for every
  such statement and quote and checks each against the Sources section of
  the principles. Its findings carry the source URL and the passage that
  settles them.
- Brief each subagent adversarially: its job is to find as many violations
  as possible; defending the draft counts as failure.
- Each subagent must read the principles file and, for a Korean draft,
  `natural-korean`'s detection criteria first, must not edit any file, and
  must return findings ordered by severity as: exact excerpt / rule
  violated / one-line why / suggested rewrite. A `natural-korean` finding
  counts only when the excerpt meets the entry's conditions, not just its
  surface form.

### Adjudication

The main agent — not the subagents — decides what changes:

- Cross-check the reports. The same sentence flagged through two different
  lenses is a strong accept signal.
- Verify every finding against the principles yourself. Reject suggestions
  that break meaning, register, or an intentional device, and keep each
  rejection with its reason for the final summary.
- For each accepted finding, record:
  - File path and line.
  - Which rule it violates (section name + a one-line restatement).
  - The original excerpt.
  - The proposed fix.

### Auto-fix exclusion zones (always skip)

Do not edit content inside any of these:

- Fenced code blocks (` ``` `).
- Blockquotes (lines starting with `>`).
- Frontmatter (`---` … `---`) authored by the user.
- URLs, file paths, and identifiers.

Metadata copy is NOT excluded: the post's title and description — whether
in `---` frontmatter or an `export const metadata` block — are user-visible
prose and always in scope. The frontmatter exclusion covers configuration
values (dates, slugs, canonical paths), not display copy.

### Auto-fix safety rules

- Apply a fix automatically only when the rule violation is unambiguous.
- Downgrade ambiguous cases (analogy fitness, claims rooted in the user's
  first-person experience, intentional repetition) to the review-only list.
- A sentence the user says they wrote or rewrote takes spacing and spelling
  fixes only; every other finding on it goes to the review-only list.
- A source-lens finding that changes a fact goes to the review-only list
  with its URL: a changed fact can remove the ground an argument stands on,
  and the author decides how the argument moves.
- A fix that changes the opening's example, a term, or a number also
  updates every later reference to it, in the body, the closing, the title,
  and the description.
- Cap auto-applied fixes at 30 per run. If exceeded, apply the highest-impact
  fixes first and report the rest in review-only format with a "further
  review needed" notice.

## 5. Output

### Auto-fix mode (default)

1. Apply each fix via `Edit`.
2. Verify as `AGENTS.md` prescribes, and also run
   `bunx prettier --check <file>` (a doubled or trailing space fails it) and
   confirm the served page shows no literal `**`.
3. Print a change summary in the form
   `<file:line> — [rule] before → after / one-line reason`.
4. If more than five entries, group by section and show counts.
5. List every sentence you added that states your own inference, one found
   in neither the original nor a source, so the user can confirm it.
6. Append a "review recommended" section listing items where automatic
   judgment was unsafe (ambiguous cases, items beyond the cap).
7. Note findings rejected during adjudication, each with its reason, so the
   user can overrule.

### Review-only mode

1. Do not call `Edit`.
2. Print findings in the form
   `<file:line> — [rule] excerpt / one-line why / one-line suggested fix`.
3. End with a 2–3 sentence overall assessment: strengths, weaknesses, the
   single highest-impact fix.

## 6. No further chaining

Review is the terminal step. Whether invoked directly or chained from
`writing-blog-post`, do not chain anything after this skill.
