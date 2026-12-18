# Working on any Adamanture repository

These rules apply to every repository in the Adamanture organization, for everyone: staff, interns and
automated agents. A repository's own `CONTRIBUTING.md` can add rules; it cannot remove these. If a rule
blocks you, ask in the issue. Do not work around it.

## 1. Never touch `main` directly

- **No pushes to `main`. Ever.** Every change, however small, goes through a branch and a pull request.
  A direct push to `main` is reported to the owner the same hour.
- **Never merge your own PR.** Intern PRs are merged by the owner only. Do not click merge on anyone's PR
  unless the owner has told you to, for that PR, in writing.
- **No force-push** to `main`, to a branch someone else works on, or to your own PR after review has
  started. To catch up with `main`, merge `main` into your branch.
- Never delete branches, tags, releases, issues or comments that are not yours.

## 2. Start from an issue

1. Every piece of work has an issue. Pick one labelled `status:ready`, or open one first.
2. Comment `[CLAIM]` with a one-line plan. Wait to be assigned before you start.
3. Branch from the latest `main`: `lane/<issue>-<slug>` (for example `lane/114-linux-shell`).
4. Open a **draft PR** early, with `Closes #<issue>` in the body.
5. Work only on the files the issue names. Need another file? Say so in the issue first.
6. At most **2** claimed issues per person. A claim lapses after **48 hours** without a `[PROGRESS]` comment.

## 3. Talk on GitHub, with a header

Start every issue or PR comment with one header, so threads can be scanned:

| Header | Use |
|---|---|
| `[CLAIM]` | You take the issue |
| `[PROGRESS]` | Short update (resets the 48-hour clock) |
| `[BLOCKED]` | You are stuck; say on what |
| `[QUESTION]` | You need an answer to continue |
| `[HANDOFF]` | You stop; say what is done and what is left |
| `[DONE]` | Ready for review |
| `[TEST]` | A manual test result: device, OS, build, steps, pass or fail |

Decisions and results live on the issue or PR, not in chat. Chat is for "please look at #123".

## 4. Commits

- Small commits, one purpose each. Message: `type(scope): what changed` (`feat`, `fix`, `refactor`, `docs`,
  `test`, `ci`, `chore`), with the issue number, e.g. `fix(web): CSP checks read the new shell paths (#121)`.
- **No attribution lines**: no `Co-Authored-By` for tools or AI, no "Generated with ..." lines, in commits or PRs.
- Never commit generated output, build folders, local config or anything ignored by `.gitignore`.

## 5. Secrets and security

- **Never commit a secret**: no `.env` files, keys, tokens, passwords, certificates or real user data. Only
  `*.example` files with placeholder values. A secret scan runs on every PR.
- If a secret reaches any branch, tell the owner **immediately**. Deleting the file is not enough; the secret
  must be revoked.
- Never post vulnerabilities, crypto or auth review findings, credentials, or account and device identifiers in
  an issue, PR or comment. Send them privately to the owner. A public note says only "security fix, see owner".
- Do not change CI config, workflows, release or deploy settings, repository settings or access without the
  owner's written approval on the issue.

## 6. Quality bar before review

- Every change has **unit tests**, and every user-visible feature has a `TESTING.md` entry: steps, expected
  result, and the test that covers it.
- Run the repository's local check (for example `bash dev/check.sh`) and paste each command with its exit code
  in the PR body.
- **No legacy code**: no compatibility shims, old-path re-exports, dead flags or commented-out code. Update the
  callers instead.
- Dependencies: latest stable release that is at least 3 days old; major upgrades in their own PR; never add a
  dependency for what a few lines can do.
- Mark the PR ready (and comment `[DONE]`) only when checks pass. CI (GitHub Actions) runs on every push to a
  pull request, draft or not, so push in batches, not after every commit.

## 7. Review

- Answer every review comment, with a commit or a reason. Do not resolve a thread someone else opened.
- Re-request review after pushing fixes. Keep the PR on its issue's scope; new findings get new issues.

## 8. Manual tests

When asked to test, follow the `TESTING.md` entry exactly and report with a `[TEST]` comment on the PR:
device and OS version, build or commit, each step, and pass or fail with a screenshot or log for any failure.
Never paste credentials, tokens or personal data in a test report.
