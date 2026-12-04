---
name: "pr-review"
description: "Review someone else's pull request and leave the findings as a pending GitHub review for the user to edit and submit. Use when asked to review a PR."
disable-model-invocation: true
argument-hint: "[pr-url|number]"
allowed-tools:
  - "Read"
  - "Skill"
  - "Bash(git fetch:*)"
  - "Bash(git show:*)"
  - "Bash(git grep:*)"
  - "Bash(git log:*)"
  - "Bash(git diff:*)"
  - "Bash(gh pr view:*)"
  - "Bash(gh pr diff:*)"
  - "Bash(gh issue view:*)"
  - "Bash(gh repo view:*)"
  - "Bash(gh api:*)"
---

## Silence

Ask nothing and write no text at all until the final output: no status updates, plans, or progress notes, not even one line before or between tool calls, such as "Reviewing PR 1824, reading the provider next" or "Still reviewing: checking the tests before posting". This holds however long the review takes. Every message before the final output contains only tool calls. It also overrides the report format and closing lines of any skill or mode active during the review.

## Arguments

`$ARGUMENTS` is a PR URL or number, or a link that leads to a PR, such as a tracker's review page. Resolve such a link to its GitHub PR with whatever can read it. If `$ARGUMENTS` is empty, review the PR of the current branch, found with `gh pr view --json number --jq .number`. If the branch has no PR, end the turn without doing or printing anything.

## Standards

The bar is `/ponytail-review` plus [standards.md](references/standards.md), which adds what it doesn't check. Breaking a rule in either is a finding, even where it reads as style.

## Steps

1. **Gather.**
   - **The PR:** `gh pr view <arg> --json number,url,title,body,author,headRefOid,closingIssuesReferences` and `gh pr diff <arg>`.
   - **Your login:** `gh api user --jq .login`.
   - **The review method:** call the `Skill` tool with `ponytail:ponytail-review` and the PR URL. Step 3 follows it.
   - **Linked tickets**, from closing references and from keys or URLs in the title, body, and branch. Read them with whatever is available, in this order: `gh` for GitHub, a connected MCP server for the tracker (look it up with `ToolSearch`), the tracker's CLI, then `WebFetch`. Skip any you can't read.
   - **Threads and your pending review:**

     ```sh
     gh api graphql -F o=<owner> -F r=<repo> -F n=<number> -f query='
       query($o: String!, $r: String!, $n: Int!) {
         repository(owner: $o, name: $r) {
           pullRequest(number: $n) {
             id
             reviews(states: PENDING, first: 1) { nodes { id body viewerDidAuthor } }
             reviewThreads(first: 100) {
               nodes { id isResolved path line comments(first: 50) { nodes { author { login } body } } }
             }
           }
         }
       }'
     ```

2. **Read the code around the diff and the project's conventions** at the PR's head, without touching the working tree. The conventions live in instruction files such as `CLAUDE.md`, `AGENTS.md`, and `CONTRIBUTING.md`, including ones in the changed directories, and in linter and formatter configs.
   - **From a clone of the PR's repository:** run `git fetch origin pull/<number>/head`, then read with `git show FETCH_HEAD:<path>` and search with `git grep <pattern> FETCH_HEAD`.
   - **From anywhere else:** use `gh api "repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>" --jq .content | base64 -d`.
3. **Review it yourself**, without subagents. Make three passes over the whole diff, and don't stop after the first finding:
   - **The behavior:** follow sections 1 to 3 of the `ponytail:ponytail-review` skill loaded in step 1. Read code only as step 2 does. Ignore its output section and drop its "Nice to have" findings.
   - **The approach:** does it do what its tickets ask, and no more?
   - **The standards, file by file:** go through every changed file and hunk in order, and check each against every section of the standards and the project's conventions from step 2. Note every violation, in every place it occurs.

   Be exhaustive the first time: the review must leave nothing for a second run to find.
   - Read every changed file in full at the head, not only its hunks.
   - There's no target number of findings. Finding a few problems in a file is no reason to look less closely at the rest of it.
   - Give tests, config, styles, docs, and deleted code the same attention as the main logic. No file is too small to check.
   - Before posting, go through the list of changed files and confirm that each hunk was checked in all three passes. Go back to any hunk you skimmed.

   Every real problem found gets a comment, wherever it occurs. If the same problem appears in several places, comment on each one, briefly. Don't flag guesses: each finding needs a concrete failure or a clear rule it breaks. A PR that is fine gets no comments.

4. **Re-review.** For each unresolved thread you started, check whether the head commit addresses it. Unaddressed threads get a reply. Addressed ones get nothing.
5. **Filter.** Drop anything an existing thread already raises at the same place, whoever wrote it, and anything a linter or formatter would catch. Don't drop a finding because a similar one was raised elsewhere.
6. **Post as pending.** Use your pending review from step 1 when `viewerDidAuthor` is true. Otherwise create one. Never create a second one, and never submit it.
   - **Create:** `addPullRequestReview(input: {pullRequestId})` with no `event`.
   - **Finding on a diff line:** `addPullRequestReviewThread(input: {pullRequestReviewId, path, line, side: RIGHT, body})`, adding `startLine` and `startSide` for a range.
   - **Reply to a thread from step 4:** `addPullRequestReviewThreadReply(input: {pullRequestReviewId, pullRequestReviewThreadId, body})`.
   - **Finding outside the diff, and anything general:** never put it in the review body, which GitHub can't edit from the discussion page and drops when the review is submitted from the diff page. Anchor a finding about code the diff doesn't touch to the nearest changed line that relates to it, saying which file or code it is about. Anything with no such line goes in the final output.

## Comments

Write like a colleague leaving a quick note on GitHub. One problem per comment, usually in one sentence and never more than two. Say what's wrong and what you'd do instead, in plain words the author can act on without context.

- Suggest or ask instead of ordering: "Could we…", "I'd drop…", "What do you think about…", "Do we need…?". When it's a real bug, still say so plainly: "This throws when `items` is empty. Could we return early?"
- Write the way people type to each other: contractions, everyday words, no em dashes. No openers, sign-offs, or filler ("Consider…", "It's worth noting…", "Nice, but…"), no stacked hedges ("might potentially"), and no words like "ensure", "leverage", "robust", or "streamline".
- Name the code (`fetchUser`, the retry loop), not "this function" or "the above".
- Use a `suggestion` block when the fix is small and exact, with a short line above it such as "Could be just:".
- Never mention the standards, this skill, or any review tooling. No praise, summaries, headings, bold, or severity labels.

For example, instead of "Remove the redundant null check, as the value is validated upstream.", write "`user` is already checked in `loadSession`, so I'd drop this guard." Instead of "Extract this logic into a shared helper to avoid duplication.", write "This matches `formatDate` in `utils/date.ts`. Could we reuse that?"

## Output

Print the one line `<N> pending comments on <pr-url>/changes` (`1 pending comment` for one), or `Nothing to flag on <pr-url>/changes` when there are no findings. Don't list or summarize the comments.

If something doesn't belong on a diff line, such as a note on the PR as a whole, print it after that line as a short list, one item per line. Print nothing else.

## Rules

1. **NEVER** write text between the first tool call and the final output. Messages in that span contain only tool calls.
2. **NEVER** review without first loading `ponytail:ponytail-review` through the `Skill` tool. Knowing what it says is not enough.
