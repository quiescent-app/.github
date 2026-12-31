# Contributing to Quiescent

These rules hold for every Quiescent repo. What differs per repo, such as its commands, is in that repo's
README.

## From issue to merge

1. Pick an open issue and assign yourself, so that two people do not do the same work. No issue for your idea?
   Open one first and say what you want to change and why.
2. Create a branch from `dev` in the app repo, and from `main` in the others. Your pull request goes back into
   the same branch.
3. Make the change, with a test if behaviour changes.
4. Run the repo's checks. `make help` lists them in the data repos.
5. Open a pull request and fill in the template. Link the issue with `Closes #12`.
   In the app repo, close the issue yourself after the merge: GitHub ignores `Closes` on pull requests into
   `dev`.
6. Ask a teammate for a review. Merge once it is approved and the checks pass.

Stuck for more than half an hour? Ask in the issue or on Slack. Say what you tried and paste the error.

## Data repos

New to quiescent-data-pipelines, quiescent-dbt or quiescent-dashboard? Read
[how the three fit together](https://github.com/quiescent-app/quiescent-dbt/blob/main/docs/how-the-repos-fit-together.md)
first. Their free tasks are on the [Data Task Board](https://github.com/orgs/quiescent-app/projects/3), which
only team members can open.

## Names

Branches are `category/yourname/short-description` and pull request titles are
`category/yourname: short description`. The
[naming guide](https://github.com/quiescent-app/quiescent/blob/main/docs/pr_and_branch_naming.md) lists the
categories.

## Changes people can see

Layout, colours, wording and charts need a before and an after screenshot in the pull request, and approval
from the project owner before the merge.

## These repos are public

Anyone can read the code, issues, pull requests and job logs. Never put these in any of them:

- passwords, keys, or anything from a `.env` file
- real usage figures, the production `metrics.json`, or a screenshot of the dashboard on real data
- names, emails or account ids of users, testers or teammates' accounts

Use the made-up data for examples and screenshots. If a secret does get out, tell the project owner straight
away. Deleting the commit is not enough: the secret has to be replaced.
