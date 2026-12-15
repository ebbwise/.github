# Contributing

Thanks for considering it. These guidelines apply to every repository in this
organisation unless a repository overrides them with its own
`CONTRIBUTING.md`.

## Health data comes first

Ebbwise handles personal health data. Whatever you change:

- Never put real health data in an issue, pull request, test fixture or log.
  Use made-up values.
- Never log or store a health value in plaintext. Each repository's
  `AGENTS.md` lists the invariants that protect this.
- User-facing wording describes patterns in a person's own data. It never
  diagnoses, predicts flares, scores disease activity or gives treatment
  advice.

## You don't need to write code

Much of what the project needs is lived experience, not programming:

- Telling us where logging is too much work on a bad day
- Checking that wording reads as neutral and supportive
- Reporting a pattern the app shows that doesn't match what you know

Open an issue describing what you noticed.

## Pull requests

1. Branch from the default branch.
2. Keep a pull request to one concern.
3. Use Conventional Commits for the PR title (`feat: ...`, `fix: ...`); it
   becomes the squash-merge commit and the release note.
4. Describe what you changed and how you verified it.

## Working with AI tools (optional)

You are the author of your change. AI tools make mistakes, so use them to help you, not to decide
the fix for you. Before you ask for review:

- never paste real health data into an AI tool
- read every changed line, and be able to explain why it is there
- run the repository's checks yourself; its `AGENTS.md` or `CONTRIBUTING` names them
- check claims in AI-written issue or pull request text against the code

If you use Claude Code, the steps below need two plugins:

```text
/plugin marketplace add austek/ustekai-skills
/plugin install pr-workflow-oss@ustekai-skills
/plugin install pr-review-toolkit@claude-plugins-official
```

The steps need `pr-workflow-oss` 1.23.0 or later. If Claude Code does not find a short command
name below, add the plugin prefix, as in `/pr-workflow-oss:next-issue`.

1. `/next-issue`, if you don't know what to work on. Tell it to ask you before it opens or updates
   a pull request.
2. Or work on an issue yourself. Understand the problem before you accept a fix.
3. `/review-pr-oss --uncommitted` for changes you have not committed, or `--branch` for committed
   ones. Judge each finding yourself.
4. `/create-pr-oss`. Ask it to show you the description before it posts.
5. `/review-pr-oss <pr> --pending`, and read the draft before you submit it.
6. `/land-pr-oss <pr> --autonomy off` or `/babysit-pr-oss <pr> --autonomy off`, so that every push
   waits for you. Every push spends runner minutes, so push once, after your local checks pass.

## Licensing

The repositories are private and not yet licensed for reuse. Contributions
are accepted on the understanding that they become part of the project
under whichever licence it later adopts.
