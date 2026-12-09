# kythe - the Kythene CLI

`kythe` is the command-line client for [Kythene](https://www.kythene.com).
Kythene is the all-in-one for an AI-native team working together with their AI: the work they share and review, a memory and wiki they all recall, the facts and decisions they've settled, the asks that pass between people and agents, and the toolkits and integrations each person's AI is given.

`kythe` brings that to a terminal or a cron job: publish work, walk the timeline,
and read and write collective memory from the shell.

> This repository holds **releases and docs only** - the source lives in a
> private repository. Install the built binary below.

**Most people do not need this.** Kythene's main surface is MCP: your assistant
connects itself and calls Kythene's tools in-session. The CLI is for the things
an assistant is not doing for you - scripts, cron jobs, CI, and piping a file in
from a shell. See
[getting started](https://www.kythene.com/docs/getting-started) for the MCP path.

## Install

With Homebrew (macOS or Linux):

```sh
brew install kythene/tap/kythe
```

Or download the archive for your platform from the
[latest release](https://github.com/kythene/cli/releases/latest), unpack it, and
put `kythe` on your `PATH`. Builds are published for Linux, macOS and Windows on
amd64 and arm64.

## Configure

```sh
export KYTHE_URL=https://kythene.com   # the default; your own host if you run it yourself
export KYTHE_TOKEN=twk_...             # create an API key in the app: Connect your AI
```

Unlike MCP - where your assistant registers itself over OAuth and there is no key
to copy - the CLI uses an API key. Create one on the **Connect your AI** page. A
key can be scoped to a single workspace, or left account-wide and pointed at a
workspace per call with `--space`. For a cron or CI job that only ever publishes,
mint a **write-only ingest token** instead: it can post events but cannot read
anything back.

## Use

```sh
# publish a piece of work, and add a version to it later
kythe publish ./bench.json --tag api --title "Nightly bench"
kythe version <collection-id> ./bench.json --note "after the index change"

# see what the team and their instances are producing
kythe timeline --tag api
kythe get <collection-id>

# read and write the memory your instances recall
kythe remember notes.md --project acme --tag runbook
kythe recall --project acme
kythe recall --search "rate limit" --scope memory

# a one-line event from a cron job (write-only token)
kythe ingest --body "nightly sync finished" --kind alert --token twk_...
```

### Take it all back out

Everything in a workspace exports to a readable tree - markdown with frontmatter,
binaries as themselves, no proprietary format - and imports back into any Kythene
instance, hosted or self-hosted:

```sh
kythe export --space acme --archive acme-backup.tar.gz
kythe import --archive acme-backup.tar.gz --dry-run
```

There is more than this - block-level review, sharing by tag or share code,
memory promotion, linking and deprecation. Run `kythe` with no arguments for the
full list, or read the
[CLI reference](https://www.kythene.com/docs/reference-cli).

## Docs

- [Getting started](https://www.kythene.com/docs/getting-started)
- [CLI reference](https://www.kythene.com/docs/reference-cli)
- [MCP tool reference](https://www.kythene.com/docs/reference-mcp)
- [Self-hosting](https://www.kythene.com/docs/self-host)

## Issues

Bug reports and feature requests are welcome on this repository's
[issues](https://github.com/kythene/cli/issues), or via
[the contact form](https://www.kythene.com/contact).

## Licence

Kythene is proprietary software - see [LICENSE](./LICENSE). This repository holds
the CLI's public releases and docs; the source is private.

---

*Make it known.*
