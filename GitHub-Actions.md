Create the file `.github/workflows/restyled.yml`:

```yaml
on:
  pull_request:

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

After the above steps have run, if there were style differences, they were corrected and committed. You can then do some or all of the things described below by adding more steps to the jobs. Note that some of these steps may require adjusting Job permissions or using a Personal Access Token.

## Open a sibling PR

Works for forks? **No**

```yaml
# TODO
```

## Push the changes

Works for forks? **Unknown**

```yaml
- run: git push
```

## Leave a comment

Works for forks? **Yes**

```yaml
# TODO
```

## Emit failing status to the PR

Works for forks? **Yes**

```yaml
- if ${{ steps.restyler.outputs.differences == 'true' }}
  run: |
    echo "Restyled found differences" >&2
    exit 1
```