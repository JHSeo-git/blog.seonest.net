# Changelog

## 2026-12-19

- Move to Bun 1.5.0 and record it as `packageManager` in `package.json`; `bun.lock` is unchanged, and Vercel still installs with its own Bun 1 release.

## 2026-12-16

- Replace ESLint and Prettier with oxlint (type-aware via oxlint-tsgolint) and oxfmt: the old rules carry over except seven with no oxlint equivalent, the correctness category is now on, the format scope still skips md/mdx, `import/no-duplicates` stands in for the import merging Prettier did, and oxfmt keeps CSS side-effect imports at the end of the import block and puts `repository` after `author` in `package.json`.
- Update dependencies to the latest compatible versions, including Next.js 16.5.2, which patches the December 15 security advisories; ESLint 9 and TypeScript 6 stay pinned because typescript-eslint and the React, import, and jsx-a11y lint plugins still do not support the newer majors.

## 2026-12-09

- Show post dates with a two-digit month (“2026년 07월”) on the home list and in the post header so the dates line up, and set the header date in tabular figures.

## 2026-12-07

- Archive “내가 책임질 수 있는 만큼만 맡기기”, “AIDLC — AI가 만들고 사람이 확인한다”, and “에이전트는 어떤 개발 사이클을 따르는가”.
- Illustrate worker coordination, shared and personal project spaces, and four ways to grant agent permissions in “Multiplayer for Agents”.
- Add “Multiplayer for Agents”, a follow-up to “Workspaces for Agents” that compares Grok Build Projects, Claude Projects, Amp Spaces, Vercel Board, Ace, Loom, and Buzz on five multiplayer criteria and lists what tools and teams need to work this way.
- Update dependencies to the latest compatible versions, including Next.js 16.5.0; ESLint 9 and TypeScript 6 stay pinned because typescript-eslint and the React, import, and jsx-a11y lint plugins do not support the newer majors yet.

## 2026-12-02

- Illustrate kernel isolation, credential proxying, CPU billing, and test execution in “Sandboxes for Agents” and move the tool-call diagram next to the spreadsheet example.
- Close “Sandboxes for Agents” with a section on agents moving off the laptop, citing Cursor, Stripe, and Ramp, and note which sandbox services can be installed on in-house servers.
- Update “Wikis for Agents” for OKF v0.2 and v0.3, the spec's move to its own organization, and openwiki through v0.9.0.
- Rewrite the opening of the post on delegating only what you can review, and unpack its vibe coding and backpressure passages.
- Tighten “Wikis for Agents”: new section titles, a closing that quotes Karpathy on why wikis get abandoned, and a collapsed aside on personal usage.
- Note in “Workspaces for Agents” that Orca and T3 Code now let teammates join in.
- Add voice and source-checking rules to the blog writing principles, a source lens to the review skill, and a pointer to both from `AGENTS.md`.
- Update dependencies to the latest compatible versions, including Next.js 16.4.6, which clears every open security advisory; ESLint 9 and TypeScript 6 stay pinned for lint-plugin compatibility.

## 2026-12-01

- Update the opening of the sandboxes post for current Claude Code defaults: auto mode decides whether to ask, and the sandbox, off by default, decides what a command can reach.
- Clarify in the sandboxes post that the token savings come from running code rather than from the sandbox, and add Claude Code's experimental Code Mode.

## 2026-11-30

- Clarify the Agent Development Lifecycle post with a shopping chatbot example that connects production traces to evaluation before the next deploy.
- Rewrite the AIDLC post's opening around one feature that is coded in two days but still ships on day ten, and say what the post covers.
- Update the AIDLC post for AI-DLC 2.11: the `/aidlc` command and installer, five phases with workflow profiles, the Operation phase, the four tenets, and automatic Construction checkpoints.
- Move the RDF rationale under the RDF section and rewrite the closing of the ontologies post.
- Polish the Korean prose of the post on delegating only what you can review.

## 2026-11-25

- Polish the Korean prose across seven published blog posts, including the opening and closing sections on ontologies and shared agent workspaces.

## 2026-11-24

- Polish the Korean prose in three notes and expand the code review note to show how people and agents can review the same PR.

## 2026-11-19

- Retitle three notes: “우리는 AI를 잘 쓰고 있을까?”, “에이전트도 동료처럼 믿어도 될까?”, and “이 리뷰, 한 번에 이해할 수 있을까?”.
- Update `natural-korean` to review revisions with `fluent-korean` and use `humanize-korean` for reported or persistent AI-style phrasing before checking the result against the original.
- Revise the Korean prose in five blog posts and three notes, including the opening and title of “내가 책임질 수 있는 만큼만 맡기기”.

## 2026-11-18

- Add "Workspaces for Agents" with illustrated examples of how teams share agent work, set permissions, carry decisions forward, and connect their existing tools.
- Refine the `natural-korean` skill with examples from "Workspaces for Agents" and clarify how to preserve agency, permissions, and claim strength in rewrites.

## 2026-11-14

- Tighten the opening of "Ontologies for Agents" around operational events and spell out what an incident record needs for an agent to judge it.

## 2026-11-13

- Extend "Ontologies for Agents" with a Netflix namespace diagram, runnable pySHACL and rdflib examples, a JSON Schema comparison for SHACL, and a clearer explanation of Turtle snapshots.
- Tighten wording across "Ontologies for Agents" and rewrite its closing around keeping the reasoning behind decisions, not only the outcome.
- Rework "Ontologies for Agents" for readability: a general-question intro, grouped graph-building principles, an Observe/Enrich/Infer/Adapt lifecycle with implementation flow, decision-model notes, a SPARQL result example, and tables and lists in place of dense prose.
- Add concise diagrams for ontology components, the knowledge loop, and the operations workflow in "Ontologies for Agents".

## 2026-11-02

- Upgrade local Node.js to 26.13.0 LTS and pin Vercel deployments to Node.js 26.x.
- Update dependencies to the latest compatible stable versions, keeping ESLint 9 and TypeScript 6 for lint-plugin compatibility.

## 2026-09-30

- Unpublish "ESLint v10 마이그레이션 가이드 정리" by moving it into the blog's `_deprecated` archive.

## 2026-09-22

- Polish Korean phrasing and paragraph transitions in "우리는 AI로 잘하고 있는 걸까" and update the cited post's like count.
- Add "우리는 AI로 잘하고 있는 걸까" with v0xium's original post, a Korean translation, and reflections on AI-assisted work.

## 2026-09-19

- Improve Korean prose and terminology in five published blog posts, using Sandboxes for Agents as the style reference.
- Clarify Korean prose in the two published notes on review size and agent reputation.

## 2026-09-18

- Hide the updated date on post detail pages while preserving modification metadata and sitemap dates.

## 2026-09-17

- Clarify Korean prose, sandbox behavior, and operating costs in Sandboxes for Agents.
