> [!IMPORTANT]
> Before using Restyled as a GitHub Action, make sure you prevent the hosted version from running. Otherwise, they may fight over the restyled branch. This can be done by uninstalling the GitHub App entirely, or configuring it for specific repositories and excluding the one where you plan to use GitHub Actions.

Create the file `.github/workflows/restyled.yml`:

```yaml
name: Restyled

on:
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  restyled:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.ref }}
      - uses: restyled-io/restyler/actions/setup@main
      - id: restyler
        uses: restyled-io/restyler/actions/run@main

      # See below
```

Then, to determine what happens when style has been corrected, add some of the things described below, salted to taste.

## Manage a sibling "Restyled PR"

```yaml
      - uses: peter-evans/create-pull-request@v6
        with:
          base: ${{ steps.restyler.outputs.restyled-base }}
          branch: ${{ steps.restyler.outputs.restyled-head }}
          title: ${{ steps.restyler.outputs.restyled-title }}
          body: ${{ steps.restyler.outputs.restyled-body }}
          labels: ${{ steps.restyler.outputs.restyled-labels }}
          reviewers: ${{ steps.restyler.outputs.restyled-reviewers }}
          team-reviewers: ${{ steps.restyler.outputs.restyled-team-reviewers }}
          delete-branch: true
```

Required permissions: `contents:write`, `pull-requests:write`.

Works for forks? **No, but** here are [more details](https://github.com/peter-evans/create-pull-request/blob/main/docs/concepts-guidelines.md#restrictions-on-repository-forks), and a [potential workaround](https://github.com/peter-evans/create-pull-request/blob/main/docs/concepts-guidelines.md#push-pull-request-branches-to-a-fork)

## Push the changes directly to the original PR

```yaml
      - run: git push
```

Required permissions: `contents:write`.

Works for forks? **No**

## Emit failing status to the original PR

```yaml
      - if: ${{ steps.restyler.outputs.differences == 'true' }}
        run: |
          echo "Restyled found differences" >&2
          exit 1
```

Required permission: none.

Works for forks? **Yes**

## Record a patch and emit instructions for applying it

```yaml
      - if: ${{ steps.restyler.outputs.differences == 'true' }}
        run: |
          curl  -d@- -o response.json <some pastebin> <<'EOM'
          ${{ steps.restyler.outputs.git-patch }}
          EOM

          read -r url < <(jq '.url' response.json)

          # Alternatively, you could use the build summary, an annotation, or the add-comment action
          cat <<EOM
          To apply these fixes, checkout your branch, run the following, and push:

            % curl $url | git -am

          EOM
```

See [here](https://github.com/lorien/awesome-pastebins) for a list of pastebin options.

Required permission: none.

Works for forks? **Yes**

## Complete reference example

```yaml
name: Restyled

on:
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  restyled:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.ref }}
      - uses: restyled-io/restyler/actions/setup@main
      - id: restyler
        uses: restyled-io/restyler/actions/run@main

      # Always make the patch available
      - if: ${{ steps.restyler.outputs.differences == 'true' }}
        run: |
          curl  -d@- -o response.json <some pastebin> <<'EOM'
          ${{ steps.restyler.outputs.git-patch }}
          EOM

          read -r url < <(jq '.url' response.json)

          cat <<EOM
          To apply these fixes, checkout your branch, run the following, and push:

            % curl $url | git -am

          EOM

      # Manage a sibling PR if we're not a fork
      - if: ${{ github.event.pull_request.head.repo.full_name == github.repository }}
        uses: peter-evans/create-pull-request@v6
        with:
          base: ${{ steps.restyler.outputs.restyled-base }}
          branch: ${{ steps.restyler.outputs.restyled-head }}
          title: ${{ steps.restyler.outputs.restyled-title }}
          body: ${{ steps.restyler.outputs.restyled-body }}
          labels: ${{ steps.restyler.outputs.restyled-labels }}
          reviewers: ${{ steps.restyler.outputs.restyled-reviewers }}
          team-reviewers: ${{ steps.restyler.outputs.restyled-team-reviewers }}
          delete-branch: true

      # And fail the original PR on differences
      - if: ${{ steps.restyler.outputs.differences == 'true' }}
        run: |
          echo "Restyled found differences" >&2
          exit 1
```