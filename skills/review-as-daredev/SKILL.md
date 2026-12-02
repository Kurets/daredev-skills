---
name: review-as-daredev
description: "Use for interactive code review of a GitHub pull request, GitLab merge request, branch, or local changes. Discuss each finding one at a time and produce a copy-ready report of the comments the user keeps. Add approved comments to a pending GitHub review or GitLab draft notes only when explicitly asked. Never publish a review."
compatibility: "Requires Git for local reviews. Remote reviews require authenticated gh for GitHub or glab for GitLab, and access to the relevant host."
disable-model-invocation: true
---

# Review as Daredev

Review the target the user names and discuss findings one at a time. Leave the code unchanged and let the user decide which comments to keep. Reading a GitHub PR or GitLab MR contacts the host; sending review comments is a separate, explicitly approved step.

Never modify repository files except to save the final report at the user's explicit request. Never create commits, push, submit or publish a review, approve, or request changes.

## 1. Resolve the target (mandatory)

The target must be explicitly stated by the user: one of

- a **PR / MR** (URL or number),
- a **branch**, or
- **local changes** (staged, unstaged, untracked, or any combination).

If the request does not clearly name one, treat the target as **not provided** and ask. Do not guess from the current branch, git status, or open PRs/MRs. Ask in a single question, with the options above. If a structured question tool (e.g. `ask_user_question`) is available, use it, grouping all open questions into one call; otherwise ask in chat.

Detect the host from the URL or `git remote`: **GitHub** → `gh`; **GitLab** → `glab` (and the GitLab API when needed). If both remotes exist or the host is unclear, ask once.

Then pin down the details, asking only about what is still ambiguous:

| Target | Diff | Ask when |
| --- | --- | --- |
| PR (GitHub) | `gh pr diff`, with base and `headRefOid` from `gh pr view` | the repo or number is unclear |
| MR (GitLab) | `glab mr diff`, with SHAs / refs from `glab mr view` (or the MR API) | the project or IID is unclear |
| Branch | merge-base of the branch and the default branch (`origin/HEAD`) up to the branch tip | the base is unclear or the branch is stacked |
| Local changes | `git diff --staged`, `git diff`, and untracked files, as the user specified | "changes" is vague. Literal "unstaged" means only the unstaged diff. Label each part in the report |

State the resolved target (host, refs, SHAs, which parts) at the top of the report.

## 2. Inspect

1. Read the full diff, the PR/MR title and description (for PRs/MRs), and applicable repository instructions.
2. Read enough surrounding code, call sites, tests, and history to understand old and new behavior. Do not judge isolated hunks.
3. Validate suspicions with targeted reads or checks. If a claim cannot be defended from the code, drop it.

## 3. Findings

### Main findings
Only concrete defects introduced by the change that the author would reasonably fix. No pre-existing problems, speculation, style preferences, architecture advice, or praise.

Priority order:
1. **Regression**: something that worked before and is now broken or silently changed. State the previous guarantee and what now fails.
2. **Correctness**: logic errors, unsafe null handling, races, security, wrong types, unhandled error paths.
3. **Other actionable**: performance, tests, docs, maintainability, only with clear impact and a specific remedy.

Each finding has:
- a number, category, severity, confidence;
- `file:line` on the new side of the diff (or `—` if it cannot be anchored to a changed line, see below);
- the failure scenario and why this change causes it;
- **Rationale** (private, for the user): evidence and reasoning;
- **Comment**: concise, author-facing, copy-ready text. Include a GitHub `suggestion` code block when the fix is small and contained.

### Optional section
After the main findings, a separate short **Optional / questions** section: nits worth mentioning and questions for the author. Same numbering. Keep it short. Skip it if empty.

No praise, no pre-existing issues.

### Nothing found
If there are no main findings, say exactly: `nothing to update, all looks good.` (Optional items may follow.) Skip the walkthrough.

### Not anchorable
A finding that cannot be attached to a changed line (e.g. a missing change in an untouched file) is still reported, marked **not anchorable**. It will not be added to a GitHub pending review or a GitLab draft note; tell the user so if they ask for one.

## 4. Discuss each finding, one at a time

Do not dump the list. Give a one-line overview (target, number of findings per category), then take the findings one by one in priority order: main findings first, then optional items and questions for the author. One finding per turn. Never batch several findings into one question.

### Per-finding contract (mandatory)

Every finding ends the same way, in this order, with nothing after step 2 until the user answers:

1. **Full finding message in chat** (normal Markdown, not inside the question tool).
2. **Decision question** via `ask_user_question` when that tool is available; otherwise the same Keep / Drop / Revise choice in chat.

Hard rules:

- **Same response, text then tool call.** The finding message and the `ask_user_question` call go out in the **same assistant response**: write the template as response text, then make the tool call in that response. Writing the finding text does not end your turn. A response that contains a finding but no question tool call is a failed turn.
- **Nothing after the Comment block.** The template's Comment blockquote is the last text before the tool call. Do not add trailing lines such as “(Waiting for your decision…)”, “Let's decide on Finding N”, or “(Re-confirming…)”; those take the place of the ask.
- **Self-check before ending.** Before you finish any response that shows a finding, confirm it includes the question tool call. If it does not, make the call now; do not end the turn.
- **Always ask.** After the finding message, you must invoke the question tool (or the chat Keep / Drop / Revise fallback). Never leave the user with only “waiting for your decision,” a status line, or silence. Never treat a typed “keep” / “drop” as a substitute for having asked — if you forgot the ask, ask now before moving on.
- **Message before ask.** Never call `ask_user_question` until the complete finding template is already in the chat message for this finding. Never put Location / What's wrong / Rationale / Proposed fix / Comment into the question fields.
- **Tools are fine before the message.** Re-read or check code if you still need evidence. Finish that work first; then emit the **complete** template in one chat message, then ask. Do not start the template, pause for more tools, and drift — if you need tools, use them before writing the finding body.
- **One finding, then stop.** After you ask, wait. Do not present Finding N+1, start another investigation, or open a second ask in the same turn.

### Finding message shape

Always use this exact shape:

```markdown
### Finding N of M — <category> | <severity> severity | <confidence> confidence

**Location:** `path/to/file.ext:LINE`

**What's wrong:** <failure scenario and why this change causes it>

**Rationale:** <private evidence and reasoning for the user>

**Proposed fix:** <specific remedy>

**Comment:**

> <copy-ready author-facing comment; include a GitHub suggestion fence when the fix is small>
```

Use `—` for Location when the finding is not anchorable. Keep labels, order, and bolding as shown; do not omit a section or fold them into free-form prose.

### Decision question

When `ask_user_question` (or equivalent) is available, call it with a brief prompt only — for example "Finding 3 of 7 — keep this comment?" — and options **Keep**, **Drop**, **Revise** (descriptions: include in the final report / exclude / adjust analysis or comment before deciding). Header may be short (e.g. "Finding 3 of 6"). Without the tool, ask the same short Keep / Drop / Revise choice in chat after the explanation and wait.

Then talk it through until the finding is settled:
- A question about the finding: answer it, citing the code. Re-read the code if needed.
- Disagreement or new information: re-evaluate honestly. Drop the finding if the user is right; hold the position, with evidence, if not.
- A revision request: update the analysis or comment text, show the revised full template, and ask again.
- A finding is settled only when the user explicitly says Keep or Drop (via the ask tool or chat), or approves the revised comment. Never treat silence or an ambiguous answer as Keep.

Only then move to the next finding. The user may ask to skip ahead, reorder, or stop; honor that and treat unvisited findings as not reviewed. Re-read relevant code before presenting a finding if the code or PR/MR head may have changed; drop findings that no longer apply and say so.

## 5. Final report

After the last finding, generate the final report as the deliverable. It contains only the findings the user kept, in their final settled wording, in priority order. Each entry:

- `path/to/file.ext:LINE` (or `:START-END`) as the heading;
- category and severity;
- the copy-ready comment, including a `suggestion` code block where useful.

Put kept findings that could not be anchored to a changed line under **Not anchorable**, and kept optional items and questions under **Optional / questions**. End with one line listing dropped findings (number and `file:line`) and any not reviewed.

The report is ready to copy as is. Output it once, in a single block of Markdown, and add nothing else. If the user asks to save it, write it to the path they name. Draft review posting happens only if the user asks (see below); do not offer it.

## 6. Draft review (only if the user asks)

Draft only when the user asks for it ("draft", "add to GitHub", "add to GitLab", "pending review", "draft notes"). Never offer to post anything visible to others. This skill sends approved comments to the host as **unpublished drafts** (a GitHub pending review or GitLab draft notes) and **never submits or publishes** them.

### Shared confirmations

Before touching the host, confirm with the user:

1. **This is a PR (GitHub) or MR (GitLab) review.** If the target was a branch or local changes, ask for the PR/MR (URL or number) and confirm the branch matches its head. If there is none, stop. Detect GitHub vs GitLab from the URL or remotes; ask if unclear.
2. **The user has reviewed all the comments** that will be added, and which ones to add. Show the exact final list (numbers, `file:line`, comment bodies) and get explicit approval. The source of truth is the final report as the user shaped it, including their revisions. Not-anchorable findings are excluded; list them and say so.

### GitHub — tools and steps

Use `gh` plus the GitHub REST/GraphQL APIs:

1. Retrieve the PR's current `headRefOid` (`gh pr view` / GraphQL) and compare it with the one used in the review. If it changed, revalidate each selected comment against the new head. Drop stale or resolved ones and tell the user which. Re-anchor if only the line moved. Show any changed comment text and get approval again.
2. Find the user's pending review for the PR and reuse it; otherwise create an empty one with `POST /repos/{owner}/{repo}/pulls/{number}/reviews` and **no `event` field**. Get its GraphQL node ID (not the REST ID).
3. Skip any comment already present in the pending review. Preserve all existing comments.
4. Add each comment with GraphQL `addPullRequestReviewThread`: `pullRequestReviewId`, exact `path`, current-head `line`, `side: RIGHT`, and the approved body.
5. Verify each comment is present on the pending review.

If GitHub rejects a comment (line not in diff, head moved, etc.), do not fall back to a standalone or issue comment. Report the error, keep the review pending, and ask whether to re-anchor, skip, or revise. Never call submit-review endpoints.

### GitLab — tools and steps

Prefer `glab` for MR metadata and draft notes. Draft commands are experimental and may not be available in the installed version; use the GitLab REST Draft Notes API when `glab` cannot do a step:

1. Retrieve the MR's current head / diff refs (`glab mr view`, or `GET /projects/:id/merge_requests/:iid`) and compare with the SHAs used in the review. If the head moved, revalidate each selected comment. Drop stale or resolved ones and tell the user which. Re-anchor if only the line moved. Show any changed comment text and get approval again.
2. List the user's existing draft notes (`glab mr note draft list`, or `GET /projects/:id/merge_requests/:iid/draft_notes`). Skip duplicates; preserve existing drafts.
3. Add each approved line comment as a **draft note** only:
   - Prefer `glab mr note draft create <iid> --file <path> --line <n> -m "..."` (new-side line; use `--old-line` only for removed lines).
   - Otherwise `POST /projects/:id/merge_requests/:iid/draft_notes` with `note` and a `position` (`position_type: text`, `base_sha` / `start_sha` / `head_sha`, `old_path` / `new_path`, `new_line` or `old_line`).
4. Verify each draft note is listed for the user and still unpublished.

If GitLab rejects a draft note (line not in diff, head moved, etc.), do not fall back to a published `glab mr note`, discussion, or issue comment. Report the error, leave other drafts unpublished, and ask whether to re-anchor, skip, or revise. Never run `glab mr note draft publish`, never call `.../draft_notes/:id/publish` or `.../draft_notes/bulk_publish`, and never set a reviewer state.

## 7. Wrap up

After a draft, give a table of each comment: added / skipped by user / revised and added / not anchorable / stale / duplicate / failed. Link the PR or MR and state that the comments are in the user's **pending review** (GitHub) or **draft notes** (GitLab), ready to inspect, edit, or submit/publish manually. Never submit or publish them.
