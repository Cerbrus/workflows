# Shared workflows

GitHub Actions workflows that several `Cerbrus` repositories call, so the logic lives in one place.

## Dependabot reviewer

`.github/workflows/dependabot-helper.yml` reviews the Dependabot pull requests of the repository that calls it. Green checks do not say whether an update changes what a product does, so a Claude agent looks at each pull request and leaves one comment with a verdict: safe to merge, merge with care, or do not merge. It never merges.

How a run goes:

1. The first job lists the open Dependabot pull requests that are at least 24 hours old, have finished their checks and were not reviewed yet for their current commit. It costs nothing.
2. For each of those, at most 3 per run, an agent reads what changed between the versions, finds where the repository uses it, judges the effect on the product, runs the repository's checks, repairs what is small and clear, and posts the comment.

The instructions for the agent are in the workflow file itself, in the `prompt` of the review job. What differs per repository is in that repository's `.github/dependabot-helper.md`.

### Using it in a repository

1. Add `.github/workflows/dependabot-helper.yml`:

    ```yaml
    name: Dependabot reviewer

    on:
        schedule:
            - cron: '30 5 * * *'
        workflow_dispatch:
            inputs:
                minimum_age_hours:
                    description: Review pull requests that are at least this many hours old
                    default: '24'
                pull_request:
                    description: Review only this pull request number, whatever its age (empty for all that are due)
                    default: ''

    permissions:
        contents: read

    concurrency:
        group: dependabot-helper
        cancel-in-progress: false

    jobs:
        review:
            uses: Cerbrus/workflows/.github/workflows/dependabot-helper.yml@master
            permissions:
                contents: write
                pull-requests: write
                issues: write
                actions: read
                checks: read
                statuses: read
                id-token: write
            with:
                minimum_age_hours: ${{ inputs.minimum_age_hours || '24' }}
                pull_request: ${{ inputs.pull_request }}
                node_version: '26'
            secrets:
                CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
    ```

2. Add `.github/dependabot-helper.md`, the notes of that repository, with these parts:
    - **What the pull request's checks cover**: what the build workflow already ran for the pull request.
    - **Where updates can matter**: places beyond the code that use packages, images or actions.
    - **Product behaviour to think of**: the parts of the product an update could change.
    - **Install and checks**: the install command and every check to run.
    - **Off limits**: folders the agent must not touch.
    - **To try by hand**: the device or place where the owner tries things after merging.
3. Set the repository secret `CLAUDE_CODE_OAUTH_TOKEN`: a subscription token made with `claude setup-token`, valid for a year. Runs count against the owner's Claude plan.
4. Install the Claude GitHub App on the repository.
5. Protect the default branch so that only the admin role can push to it: the agent installs proposed package versions while it holds a token that may write to the repository.

Other inputs: `pull_requests_per_run` (3), `reviews_per_pull_request` (3) and `model` (`claude-sonnet-5-5`). One review gets at most 60 steps and 30 minutes.

To review right away, start the workflow by hand with the age set to 0 or with one pull request number.

### Changing it

A change to the workflow file reaches every calling repository at its next run, because they call `@master`. Only the admin role can push to `master` here, for the same reason as in the calling repositories.
