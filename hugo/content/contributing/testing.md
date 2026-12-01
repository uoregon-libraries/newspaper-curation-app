---
title: Testing
weight: 40
description: Automated and manual testing of NCA
---

## Unit Testing

Running unit tests is easy:

```bash
make test
```

This compiles all of the code and tests any `*_test.go` files. Test coverage is
spotty at best right now, but the compile-time checks, and static analysis run
by `make`, catch most of the kinds of problems you'd test for in
PHP/Ruby/Python/etc (variable typos, misuse of a function, etc.)

Contributors: feel free to add more unit tests to improve overall coverage!

## Manual Testing

Manually testing NCA can be time-consuming, as you have to find, copy, and then
load issues into NCA, enter metadata, etc. If you repeat this often enough, you
may find the project's "test" directory helpful. It contains documentation and
tools which are meant to make real-world-like testing a lot easier.

A test-only stack can be run via `test/stack/compose`. This is basically the
same as the [dev stack][1], but force-configured for a test environment: your
dev environment / overrides aren't used, it has its own data volumes, etc.

There are also a few test recipes to do end-to-end "automanual" test runs. View
the README.md file in the test directory for details.

[1]: <{{% ref "dev-guide" %}}>

### Saving State

At any time you can save and restore a stack's state with `scripts/savepoint
save <name>` and `scripts/savepoint restore <name>`. A save point holds **all
files** in the stack's workflow tree as well as its data volumes (databases,
Solr indexes, etc.), using `podman volume export` and `import`. Dev save points
go in `backup/`; the test stack's helpers (see the test README) keep its save
points in `test/var/savepoints`.

This can be very handy for verifying a process such as generating batches,
where you may want to have the same initial state, but see what happens as you
tweak settings (or code).
