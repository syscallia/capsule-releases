# Capsule

Capsule runs Cursor agents in containers. A lead agent takes your goal, has
worker agents do the work on the models it picks, and tries things in
throwaway containers. Your machine only runs Capsule and a container runtime;
nothing an agent does reaches your files until you promote its workspace.

This repository holds what Capsule publishes and nothing else: its releases
(the program for Linux on x86_64, its checksums, and the installer), and its
[skills](skills/).

## Install

```bash
curl -fsSL https://github.com/syscallia/capsule-releases/releases/latest/download/install.sh | sh
```

It needs Linux on x86_64, git, and Docker or Podman. The script asks for no
special rights and puts nothing outside your home directory:

1. it downloads the program and the release's checksums, checks the one
   against the other, and that the program runs here;
2. it runs `capsule install` from the download, which puts nothing in place
   before the machine was shown to have what Capsule needs: git and Docker
   or Podman are there, the container runtime answers, the agent image
   builds (a few minutes the first time, and it needs the network), and
   agents run in it, in containers of their own (some twenty seconds of
   checks, each said on a line). Only then is the program put in
   `~/.local/bin` (it says so when that directory is not on your `PATH`).

If a requirement is not met, it says which, and the machine is left as it
was: nothing is installed, and a Capsule that was there stays, with its
agent image.

| Set | To |
|---|---|
| `CAPSULE_VERSION=0.1.2` | Install that version, not the latest |
| `CAPSULE_INSTALL_DIR=<dir>` | Install in another directory than `~/.local/bin` |

## Upgrade

```bash
capsule upgrade           # to the latest release, when it is newer
capsule upgrade --check   # only says whether one is out
```

Capsule also asks by itself: when its TUI starts and a newer release is out,
it asks once whether to upgrade (`y` is the yes; any other key is a no).
The look is one request to github.com, at most once a day, and
`CAPSULE_UPGRADE_CHECK=off` turns it off.

An upgrade downloads the release's program, checks it against the release's
checksums and that it is the version it was fetched as, and has it install
itself where the old one is: after the same checks of the machine as a
first install, and not at all if one fails (the old version stays). It only
goes forward. The line above upgrades as well.

## Skills

A skill is a way of working, written down once (how a task is planned and
checked, how a release is cut) for the agents of a run to follow. Capsule's
skills are in [`skills/`](skills/): each is a directory with a `SKILL.md`,
in the format Cursor and Claude Code use, and `index.json` names every file
with its SHA-256.

```bash
capsule skills update          # fetch them: each file is checked against the index
capsule skills                 # the skills here, and the ones every run follows
```

Capsule fetches nothing by itself. When its TUI starts and the skills here
are not the ones it keeps, it asks once whether to fetch them (`y` is the
yes; any other key is a no). You name the skills a run follows: `/skill
<name>` in the TUI, `--skill <name>` for `capsule leader run`, or
`CAPSULE_SKILLS=<names>` for every run. The lead agent is given those in
full, and the list of the others.

Skills are not signed: the check against the index catches a download that
was cut short or altered on the way, and says nothing about this repository
itself.

## First steps

Agents need a Cursor API key: put the line `CURSOR_API_KEY=<key>` in the
file `~/.config/capsule`, and keep that file to yourself (`chmod 600`). Then:

```bash
capsule doctor     # checks the key (and the machine again)
capsule tui        # in a git repository
```

`capsule --help` lists the commands.

## What a release holds

- `capsule-x86_64-linux`, the program, linked statically: it runs on any
  Linux of that architecture, whatever C library the system has;
- `SHA256SUMS`, the checksums of the program and of the installer;
- `install.sh`, the installer.

The check against the checksums, by the script and by an upgrade, catches a
download that was cut short or altered on the way. It says nothing about
the release itself: the program and its checksums come from the same place.
Releases are not signed.

## Uninstall

```bash
capsule uninstall --dry-run   # says what there is and what would be asked; changes nothing
capsule uninstall
```

It removes the agent image, what Capsule keeps between starts and the
program. It asks before touching anything of yours: each workspace of the
repositories Capsule was used in, shown with the work in it that was never
promoted; the transcripts of the runs; your settings file, which is kept
unless you say yes.
