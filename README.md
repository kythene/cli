# kythe - the Kythene CLI

`kythe` is the command-line client for [Kythene](https://kythene.com), the shared
context layer for AI-native teams: publish work, walk the timeline, and read and
write collective memory from a terminal.

> This repository holds **releases and docs only** - the source lives in Kythene's
> private repository. Install the built binary below.

## Install

Download the binary for your platform from the
[latest release](https://github.com/kythene/cli/releases/latest) and put it on your
`PATH` as `kythe`. (A Homebrew tap and an install script will follow.)

## Configure

```sh
export KYTHENE_URL=https://app.kythene.com   # your own host if self-hosting
export KYTHENE_TOKEN=twk_...                  # create an API key in the app: Connect your AI
```

## Use

```sh
kythe publish ./bench.json --tag api --title "Nightly bench"
kythe timeline --tag api
kythe remember notes.md --project acme
kythe recall --project acme
```

Full command reference and guides: [kythene.com/docs](https://kythene.com/docs).

Make it known.
