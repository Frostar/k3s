---
description: Open or update a k3s pull request, wait for GitHub Copilot review, and address every finding before merging.
---

Follow `AGENTS.md` for validation, commits and PR descriptions. Work on the requested PR only.

1. Open the PR or locate the existing one. Record its head SHA. GitHub automatically assigns Copilot in this repository. Do not add the reviewer or request a review manually.
2. Wait for a submitted GitHub Copilot review on that SHA. Use `gh pr view <number> --json headRefOid,reviews,reviewRequests` and check the review author (`copilot-pull-request-reviewer`), commit and submission time. A `COMMENTED` review counts; a pending, dismissed, failed or skipped review does not. An empty request list is not proof of completion.
3. Read the review body and all inline threads, including earlier rounds. For each finding, either push a validated fix and reply with the commit, or explain in a reply why no change is warranted. Resolve each thread only after replying. Never silently dismiss feedback.
4. If the head changes, repeat the review cycle. If review cannot complete, leave the PR open and report the blocker. Do not enable auto-merge while waiting.
5. Only merge when authorized and all required checks pass. Recheck the head, reviews and unresolved feedback immediately before merging. Use `gh pr merge <number> --match-head-commit <reviewed-sha>` with the repository's merge strategy.
