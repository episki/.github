# Shared GitHub workflows

Reusable workflows for episki repositories.

## `review-gate`

Holds a pull request until GitHub Copilot has reviewed it, by posting a `copilot-review` commit status. Make that status a required check.

```yaml
name: review-gate

on:
  pull_request_target:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review, edited]
  merge_group:
    types: [checks_requested]

permissions: {}

jobs:
  gate:
    permissions:
      pull-requests: read
      statuses: write
    uses: episki/.github/.github/workflows/review-gate.yml@<full commit SHA> # v1.0.0
```

- Pin to a full commit SHA with the version in a comment. Dependabot keeps both current.
- Call it from `pull_request_target`, not `pull_request`: a pull request could otherwise edit the gate that checks it.
- Give the job only the two permissions above, and pass no secrets.
- **Public repositories** need an Actions policy (Settings → Actions → Policies) that allows `pull_request_target`, limited to the calling workflow's file. GitHub blocks that event in public repositories by default, and the run ends in `startup_failure` without one.

| `copilot-review` | Meaning |
| --- | --- |
| pending | Copilot has not reviewed yet, the pull request is a draft, or the run was cancelled or lost: re-run the job |
| success | Copilot has reviewed, the author is Dependabot, or this is a merge queue run, whose pull request already passed |
| failure | No review after 20 minutes: request one, then re-run the job |
| error | The job broke: re-run it |

The security rules this workflow must keep are at the top of [`review-gate.yml`](.github/workflows/review-gate.yml).
