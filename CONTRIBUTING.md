# Contributing to triaxis-ventures

Thanks for helping. This repo is maintained by Triaxis Ventures. The rules below are short; please
follow them so every change stays reviewable and every claim stays checkable.

## Workflow

1. Open an issue first for anything bigger than a small fix, so the plan can be agreed.
2. Branch from `main`. Use a prefix: `feat/`, `fix/`, `docs/`, `chore/`.
3. One pull request per change. Never commit to `main` directly, and never force-push a
   shared branch.
4. Bug fixes start with a failing test that shows the bug, then the fix that makes it pass.
5. Run the checks below before you open the PR, and paste the commands and their results
   (for example "12 passed") into the PR description.
6. PRs are merged with a merge commit once checks pass and review threads are resolved.

## Checks

There are no tests and no CI here. Run the linter before you open a PR:

```bash
npm install      # postinstall runs `wix sync-types`, which needs the Wix CLI signed in
npm run lint     # must report no problems
```

Remember that code merged to `main` is picked up by the linked Wix site.

## Writing docs and claims

- Every status, number or URL in a README or doc must be checkable: link the file, PR, workflow
  run or command that shows it. Anything else is marked *founder-stated* or left out.
- Document environment variables by name only. Never paste a secret value, token or key into an
  issue, PR, commit or doc. Keep real values in an untracked `.env` file.

## Reporting a security problem

Please do not put vulnerability details in a public issue. Open an issue that only says you have a
security report and asks for a private contact, and the maintainer will reply.
