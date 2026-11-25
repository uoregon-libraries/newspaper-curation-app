---
title: Add Configuration Settings
weight: 20
description: Adding a new configuration setting
---

Occasionally we need a new setting to be created so that users have a bit more
control over the inner workings of NCA. This details the process of adding
settings:

- Open up [`src/config/config.go`][1] and add a value to the Config struct.
- Choose the data type. In most cases a primitive is fine: string, int,
  float64, etc.
- Decide if the value should be pulled directly from the `settings` file or if
  you need to massage data manually. The former is usually the best option, but
  not always possible.
- If the value is pulled directly from `settings`, set up the struct tags:
  - At a minimum you must define which `settings` value will populate the Go
    config structure; e.g., the `config.Ghostscript` value specifies
    `setting:"GHOSTSCRIPT"` in the struct tag, telling us the `settings` file's
    "GHOSTSCRIPT" value is to be used.
  - If you want validation, use a "type" struct tag, e.g., the "Webroot"
    setting uses `type:"url"` to specify that the value *must* be a valid URL.
- If the value is not directly pulled from `settings`, modify `Parse()` to read
  the raw setting and set the config field accordingly.
- Open `settings-example` and add the setting with some documentation
  (bash-style comments) explaning what it does and how it should be used. When
  you can, make sure the default "just works" in the container setup: the NCA
  image uses `settings-example` as its settings file.
- If the setting could differ between environments, expose it to the
  containers: add an `NCA_<SETTING>` entry to `x-nca-env` in `compose.yml`,
  interpolated from a variable documented in `.env.example`. Only binary
  paths, workflow paths, template paths, and internal service addresses stay
  unexposed, since the image and `compose.yml` fix those. Make it required
  (`${X:?X must be set}`), with its value in `.env.example`, rather than
  giving it a default in `compose.yml`, so the stack refuses to start without
  it and its default lives in one place. Only use a `:-` default when leaving
  the value out has a meaning of its own (e.g., `NCA_DEBUG` is off unless
  somebody turns it on). A default can't contain `}` (podman-compose ends it
  there), so a value like `{{lccn}}/marc.xml` can't have one anyway.

Notes:

- If you need more validation than what is provided, you can add that to the
  `Parse()` function. `MinimumIssuePages`, for instance, ensures it's always at
  least 1.
- If you add a workflow path, add it to `emptyWorkflowDirs` in
  [`test/harness/sources.go`][2], so loading test issues empties it. Give its
  setting the `path,create` type, like the other workflow paths, so NCA
  creates the directory.

[1]: <https://github.com/uoregon-libraries/newspaper-curation-app/blob/main/src/config/config.go>
[2]: <https://github.com/uoregon-libraries/newspaper-curation-app/blob/main/test/harness/sources.go>
