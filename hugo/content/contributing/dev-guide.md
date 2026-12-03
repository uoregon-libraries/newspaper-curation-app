---
title: Developer's Guide
weight: 10
description: Developing on NCA
---

Development happens entirely in containers, and preferably in podman-compose.
With NCA, the various derivative tools, two separate ONI instances and *their*
dependencies... it just gets weird to not encapsulate the whole thing in a
giant containerized stack.

You can mount the project into the NCA containers to speed up the
edit-compile-test loop. On restart, containers recompile what they need to run,
so `podman compose restart web` is more or less the same process as running it
locally and doing `CTRL+C`, `make`, and `./bin/server ...`, and just about as
fast. See the compose override example.

## Requirements

- [Podman](https://podman.io/) and
  [podman-compose](https://github.com/containers/podman-compose) 1.6.0 or newer
  (older versions ignore `COMPOSE_PROFILES`; see [Profiles](#profiles)). The
  scripts (`scripts/reset`, `scripts/savepoint`, and the test stack's) call
  podman directly, and rely on rootless podman to keep container-written files
  on your host owned by you. Docker isn't directly supported anymore.
- Optionally, a supported version of [Go](https://golang.org/dl/), for editor
  tooling, running `make validate` / `make test` outside a container, etc. NCA
  itself is compiled in its containers.

## Environment Setup

Get the code:

```bash
git clone git@github.com:uoregon-libraries/newspaper-curation-app.git nca
cd nca
```

*(Note that you don't **have** to call the directory "nca", but docs are written
assuming you will)*

### Configure

```bash
cp .env.example .env
cp compose.override.example.yml compose.override.yml
```

- `.env` holds all environment-specific configuration: URLs, credentials, which
  optional services run, etc. Its defaults are meant for dev, and may just work
  without changes, *but read through it just in case*.
- `compose.override.yml` is only for structural changes: which services expose
  ports, host directories for volumes, and the dev build target. Never put env
  vars here, never put config here. If `.env` doesn't expose something you
  need, add it to `compose.yml` and `.env.example`.

**Note**: variables exported in your shell *silently override `.env`*, so watch
out for collisions (e.g., a `DB_PASSWORD` from some other project).

### Start the stack

```bash
mkdir -p DEV-VOLS/news DEV-VOLS/batches DEV-VOLS/issue-cache
podman compose up -d
```

The example override binds volumes to directories in `DEV-VOLS`, which have
to exist before the stack starts: podman won't create them. The first `up`
builds the images, which is slow. NCA migrates its database whenever it
starts.

Once it's up, with `.env.example`'s ports:

- NCA: <http://localhost:3333/nca> (<http://localhost:3333> redirects
  there). Dev runs in debug mode
  (`NCA_DEBUG=true`), so you pick who you are with a query parameter: e.g.,
  <http://localhost:3333/nca?debuguser=sysop>.
- ONI production: <http://localhost:8080>, and staging:
  <http://localhost:8082>
- SFTPGo's web admin: <http://localhost:8081> (login "admin", password
  "password")

The first start can take ten minutes or more while NCA caches issue data from
the live site (`NEWS_WEBROOT`). The example override keeps the cache in
`DEV-VOLS/issue-cache`. *Use this* so it's a one-time cost!

`NEWS_WEBROOT` has to point at a real ONI site with NCA's JSON endpoints
patched in (see [Services][services]), which is why dev uses Oregon's live
site instead of the local ONI.

[services]: <{{% ref "/setup/services" %}}>

### Seed data

A new database has one user, "sysop", and nothing else. You *really* want to
start the stack with some dummy data:

```bash
scripts/reset
podman compose up -d
```

This gives you a bunch of seed data, which is critical for quickly starting on
dev work: MARC org codes, users (one per NCA role), titles (from
`test/sources/marc-xml`), and optionally issues (with the `--issues` flag).

Note that `scripts/reset` starts by **deleting all of the core data across the
*entire stack***: NCA's database, both ONIs' databases and Solr indexes,
SFTPGo's data, workflow dirs, ... probably more things I can't recall. Don't
run `reset` except when that's what you actually want, a reset / fresh start.

Also note that the issue cache is never deleted by `reset`. It's derived data,
not "core", and has to be fetched from a live ONI so it can take a very long
time to load. Hence, it sticks around across resets.

### Daily Dev

Standard podman compose stuff: `podman compose up -d`, `podman compose down`,
`podman compose ps`, `podman compose restart web`, etc.

**Always** make sure your volume dirs exist! Podman is *not great* about
explaining startup failures, and 90% of the time it's because something like
`DEV-VOLS/news` doesn't exist after doing a manual data purge.... *(As
mentioned above, **use `scripts/reset` to prepare an NCA setup**! It's slow but
it avoids problems like this)*

One-off commands have a special service (`cli`) that's only available in the
`tools` profile to keep things tidy. Use it like this:

```bash
podman compose --profile tools run --rm cli queue-batches
podman compose --profile tools run --rm cli run-jobs requeue 1
podman compose --profile tools run --rm cli bash
```

NCA binaries don't need `-c <settings file>`, as the container sets
`NCA_CONFIG` for you.

`run` doesn't build a missing image the way `up` does, so build the `cli`
image before you first use it, and whenever the Dockerfile changes: `podman
compose --profile tools build cli`.

### Edit, compile, test

Assuming you used the override more or less as-is, your code is mounted into
the NCA containers, and those same containers compile whatever binary they need
when they start. Edit, restart the stack (`podman compose restart
[service...]`), test.

The compile phase doesn't validate anything, so it's faster for quick dev
loops, but less thorough. You can rely on the github actions to run tests, or
just install Go on your host and run them manually. A simple `make` runs basic
linting in addition to compiling, and `make test` runs all the unit tests.

The `cli` container rebuilds the binary you run, so `podman compose --profile
tools run --rm cli queue-batches` builds `src/cmd/queue-batches` every time
it's run. Freshness guaranteed!

The containers' compiled binaries (and Go's caches) live in volumes, so they
never mix with anything you build on your host, which is generally good, but
you do have to remember what you have in your local `bin` is not what the
containers have.

Note that if you don't want to install Go locally, you can validate / test via
the `cli` container:

```bash
podman compose --profile tools run --rm cli make validate
podman compose --profile tools run --rm cli make test
```

### Profiles

Optional services are grouped into compose profiles, enabled by
`COMPOSE_PROFILES` in `.env`:

- `local-dev`: the staging and production ONI stacks and their agents
- `sftpgo`: SFTPGo
- `tools`: the `cli` service for one-off commands, which you enable with an
  explicit `--profile tools`

podman-compose before 1.6.0 ignores `COMPOSE_PROFILES`, which means you have to
manually add `--profiles ...` to each command, which is super uncool. To work
around this, use `scripts/compose`.

### Volumes and files

NCA's workflow tree (uploads, page review, batches, etc.) is the `news` volume.
The example override binds it to `DEV-VOLS/news`, so you can look at and change
files directly. The issue cache lives in `DEV-VOLS/issue-cache`. Finalized
batches in `DEV-VOLS/batches`. You can bind them somewhere else, but git
ignores `DEV-VOLS` and docs assume you stay with that. Scripts (reset,
savepoint) check podman, though, so you won't break anything by moving volumes.

### Save points

`scripts/savepoint` creates or restores stack state:

- `scripts/savepoint save <name>` creates `backup/<name>`
- `scripts/savepoint restore <name>` restores from `backup/<name>`

Backups include raw data for MariaDBs, Solr instances, and the workflow dirs.
Basically everything in a volume (host-mounted or not) that defines your
stack's state, *except* the issue cache. Again, this is derived from production
data, and rebuilt regularly, so it should never matter if it's destroyed or
even wrong in some way, as it will eventually auto-fix itself.

## Test Data

You won't get far without setting up some test issues. NCA has a rudimentary
setup for grabbing issues from a live server and turning them into testable
data for local use. `scripts/reset --issues` loads them into your dev stack.

For repeatable testing, there's a separate test stack, run with
`test/stack/compose` the same way `podman compose` runs the dev stack, and
scripted test recipes that drive it. It's completely isolated and
self-contained, so your `.env` and override won't affect testing, and testing
never touches your dev stack's data.

The processes are detailed in the `test` subdirectory of the NCA project and
explained at a high level on the [Testing][testing] page.

[testing]: <{{% ref "testing" %}}>

## Coding

Most source code lives under `src/` and is broken up by "local" packages.
Everything which compiles into a standalone binary lives in `src/cmd/`.
Comprehensive documentation exists only in the source code, but can be viewed
with `go doc`; e.g.:

```bash
# Read the entire "issuefinder" package's documentation
go doc ./src/issuefinder

# Read the Finder type's documentation
go doc ./src/issuefinder Finder
```

Note that some packages are now under `internal/`, and the eventual goal is to
make a more "idiomatic" repository where commands live directly under `cmd/`,
and their shared (but private) packages all live under `internal/`. Packages
that could be reused elsewhere would then have to live at the top level, too.
We don't have any packages that currently make sense to share, fortunately, but
if we do, it'll muddy up the repo a bit. Thanks for nothing, Go. (Remember Dave
Cheney's `gb`? I sure do.)

### Validation

`make` will do basic linting and then compile the code if there were no
compiliation / linter errors.

There are a few unit tests which can be executed via `make test`. Coverage is
spotty at best, but some level of sanity-checking does exist. More
comprehensive end-to-end testing is explained in the
[Testing](/contributing/testing) page.

### General Development Notes

- New migrations run automatically when web or workers start. After other
  major changes (e.g., to `compose.override.yml` or `.env`), bring the whole
  stack down and back up: `podman compose down && podman compose up -d`
- If things seem "weird", bring the whole stack down and back up. Do a full
  reset as a last resort (`scripts/reset`).
- If you suspect a stale build, remove the `dev-bin` volume (with the stack
  down) and the containers will rebuild everything. The `go-cache` volume
  holds Go's build and module caches, and can be removed the same way.
