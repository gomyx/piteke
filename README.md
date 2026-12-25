# falebuz

falebuz is a small command-line program. Its purpose is to take something that arrived in one piece and lay its contents out where you want them, without surprises along the way. You start it from a terminal, name what you received and where it should go, and read a short account of what happened. It suits people who handle deliveries from colleagues, customers or public mirrors and want the same careful routine every single time, whether they type it by hand or call it from a scheduled job.

Read this page in order the first time. It covers installing, a first trial on something harmless, the everyday choices, what the result codes tell a script, and where you still need your own judgement. Each step is short. If you have ever cleaned a working folder after a careless unpacking, the payoff will be obvious before you reach the end, and you can keep the habit for good.

## The job

falebuz is an archive extractor written in Bash. It reads the list of entries first, creates one destination folder and rejects any entry that would land outside it. That path check is the feature you will rely on most.

## Install it

Copy the script named `falebuz` onto your path and set the execute bit. Building from source is the alternative and leaves a single binary.

## Task: look inside

```bash
falebuz vendor-drop.zip --list
```

## Task: unpack in a build

```bash
falebuz vendor-drop.zip --into build/vendor --timeout 15 || exit 1
```

The trailing clause stops the build as soon as anything goes wrong.

## Choices

Shared values belong in `.falebuz.toml`.

- `--into DIR` sets where entries go.
- `--list` shows them without writing.
- `--batch-size N` groups writes, with 64 items as the maximum.
- `--timeout N` abandons a stalled run; the starting value is 15 seconds.
- `--port N` sets the local port, 38666 unless changed.

## Result codes

| Code | Meaning | Your move |
|---|---|---|
| 0 | ok | continue |
| 1 | problems found | read the refused entries |
| 4 | bad input | check the path and the download |

## Sample

```
vendor-drop.zip -> build/vendor
  lib/adapter.so        ok
  /usr/local/bin/helper refused: absolute path
  notes/README          ok
2 ok, 1 refused
```

## Limits

A clean run says nothing about whether the delivered programs are trustworthy. Verify the sender and any published checksum before you execute anything. Encrypted containers are not supported.

Nothing gets repacked or converted. Existing entries in the destination are left untouched and reported, so choose an empty folder for repeatable builds. On a slow network share the short default limit can cut a large delivery off; raise it for that job only, and keep the tight value elsewhere so a stuck run does not sit unnoticed overnight. When an entry is refused, ask the supplier how the bundle was made instead of unpacking it by another route.

Make the habit concrete for your team. Agree that nothing from outside is unpacked directly into a project folder. It goes into a scratch directory first, gets a quick listing, and only then moves where it belongs. That rule takes a minute to explain and prevents the messy afternoon where nobody can tell which items were yours.

When you automate, log the full output alongside the build. If a supplier changes how they package things, the difference between two logs shows it at once: a new top folder, a renamed library, a fresh refusal. Raise those with the sender early. They often do not realise their packaging changed, and a short note saves both sides a round of guesswork next month.

Review the habit after a month. If people skip the listing step because it feels slow, put both commands in one short wrapper that pauses for a yes before writing anything.
