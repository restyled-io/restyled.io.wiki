The CLI that Restyled uses to actually execute auto-fixers can be run locally as a Docker image.

## Pre-requisites

cURL, Docker.

## Installation

```console
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/restyled-io/restyler/main/install | sudo sh
```

## Usage

```console
% restyle --help
Usage: restyle [--debug] [--trace] [--color WHEN] [--host-directory DIRECTORY]
               [--no-commit] PATH [PATH]

  Restyle local files

Available options:
  --debug                  Enable debug logging
  --trace                  Enable trace logging
  --color WHEN             When to use color: always|never|auto
  --host-directory DIRECTORY
                           Working directory on host, if dockerized
  --no-commit              Don't make commits for restyle changes
  -h,--help                Show this help text
```

### Examples

```
restyle src/**/*.hs
```

```
find src/ -name '*.hs' -exec restyle {} +
```

## Caveats

`restyle` will use the `remote_files` stanza of your configuration if present. This may leave extra files in your working directory afterwards.

Restyled, in general, operates on only files changed in a PR and in a fresh clone. This makes it run quickly and avoid many issues related to unexpected or non-source files. If you chose to run (e.g.) `restyle-path .`, these expectations are not met and that may lead to errors.

You can simulate the behavior of restyling changed files only locally by passing a list from `git diff` to `xargs restyle`. For example,

```console
git diff main..HEAD --name-only | xargs restyle
```