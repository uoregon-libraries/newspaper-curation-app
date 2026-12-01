### Changed

Dev:

- Development now happens entirely in containers. The "hybrid" setup (NCA
  binaries on the host, services in Docker) is gone: NCA's web server, job
  runner, and one-off commands run in containers with your checkout mounted,
  and rebuild from it whenever they start. See the Developer's Guide.
- The compose setup requires podman and podman-compose; Docker is no longer
  supported (it *might* work, but scripts run `podman`, docs say "podman", etc.
  Use docker at your own risk). Dev needs podman-compose 1.6.0 or newer.
- The web proxy is now Caddy instead of nginx.
- MariaDB is pinned to 12.3 (LTS) instead of `latest`.
- Major changes to dev tooling and scripting, as well as the "auto-manual"
  testing stuff. If you used NCA in the past you'll likely need to reread the
  dev docs in full.
- Loading test issues copies instead of hard-linking now, so things are slower
  but less brittle (works across podman volumes, accidental changes don't hose
  the sources, etc.)
- Test recipes keep are slightly more repeatable now

All:

- Podman compose is now the preferred way to run NCA, dev or production. But we
  haven't tested in prod. So... have fun!
  - (It's still pretty easy to run in a normal VM without containers, we're
    just working on making containers the way to go for all environments)
- `run-jobs --exit-when-done` exits five seconds after the last job finishes,
  once the folder scans it runs at startup are done, instead of always waiting
  30 seconds before it starts checking.
  - The 30-second delay was usually slower than actually waiting for jobs to
    finish, but sometimes exited *before* disk scans were done, so this is both
    faster **and** less brittle.
  - This is mostly here to improve the auto-manual testing. Production setups
    probably didn't use `--exit-when-done`, but if you somehow relied on the
    30-second delay, be aware it's changed.

### Added

Dev:

- `NCA_DEBUG=true` turns on the web server's debug mode, same as `--debug`.
- `.env` settings control public URLs, including ports. Once you set up your
  `.env`, no more making sure compose overrides match command-line args, etc.
- Every setting that can differ between environments can be set in `.env`.
  Previously the "hybrid" setup expected you to use a settings file instead of
  environment overrides for most things.

All:

- `NCA_CONFIG` can be used in place of `-c` / `--config` for every NCA binary.
- Added a rootless podman systemd user unit for the stack
  (`docker/nca@.service`) and a "Containers" page in the setup docs to help
  prepare for production-in-podman setups.

### Removed

- The hybrid-developer setup is gone. Its documentation, too. It was a bad idea
  that just kept getting worse, and now it's gone. Do not mourn its passing.
  - This also resulted in removing many "helper" scripts that did far more harm
    than help.
- The "Replacing Live Issues" docs and `scripts/help-remove-issues.go`. The
  helper needed `find-issues`, which was removed in v6.3.0, so the process has
  been broken since then, and it was always iffy.
- Dead scripts: `docker/tag-latest.sh` and `docker/force-tag-latest.sh` (built
  a compose service that no longer exists), `test/mets.sh` (used the long-gone
  `rewrite-mets` command), and `scripts/fake-oni-manager.go` (faked ONI's
  `manage.py`, which NCA hasn't called since moving to the ONI Agent)

### Migration

Dev:

- Install (or upgrade) podman and podman-compose 1.6.0 or newer.
- Create `.env` from `.env.example`
  - Look at your old `settings` file and make sure `.env` contains whatever
    you cared about in a dev environment. Most settings won't need changes,
    but if you relied on workflow settings (`MIN_BATCH_SIZE`,
    `DURATION_ISSUE_CONSIDERED_NEW`, etc.), port those.
- Replace your `compose.override.yml` with `compose.override.example.yml`
- Create volume directories (`mkdir -p DEV-VOLS/news DEV-VOLS/batches DEV-VOLS/issue-cache`)
- Run `scripts/reset` (or `scripts/reset --issues`) and `podman compose up -d` to start fresh
- Note that dev NCA now lives under a path, at <http://localhost:3333/nca>,
  to help validate the sub-path Caddy setup.

Production:

- Systems shouldn't need changes, but you're encouraged to give the podman
  setup a try (in a staging environment first!)
