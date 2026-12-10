# randoli

`randoli` is the command line tool for the Randoli dataplane on a Kubernetes cluster. It checks the cluster
before an install, works out the right Helm values for it, confirms afterwards that everything came up, and
tells you whether an installed release can be upgraded.

The checks only read your cluster and work with whatever you install with: Helm, Argo CD, Flux or a pipeline.
Two commands can also apply the chart for you; they are experimental, and `helm` is always there as the fallback.

**Latest release: https://github.com/randoli/randoli-cli/releases/latest**

This repository only hosts the released binaries and this documentation. Releases are built and
published automatically from Randoli's source repository.

## What it does

| Capability | Command | What you get | Changes the cluster | Status |
|---|---|---|---|---|
| Pre-install check | `randoli pre-install-check` | What observability tooling the cluster already has (node-exporter, kube-state-metrics, Prometheus operator, OpenTelemetry, Loki, Tempo, other agents), blockers and warnings, StorageClasses, node capacity, OpenShift | No, read-only | Stable |
| Plan | `randoli plan` | A `values.yaml` checked against the chart's schema, the install command, and a `PLAN.md` explaining each choice and what to do first | No, writes local files | Stable |
| Pre-upgrade check | `randoli pre-upgrade-check` | Whether the installed release can move to the new chart: release state, version path, carried-over values validated against the new chart, StorageClasses, cluster scan | No, read-only | Stable |
| Post-install check | `randoli post-install-check` | A checklist that the release is deployed, workloads are ready, nothing is crash-looping or unschedulable, and volumes are bound; waits for the rollout | No, read-only | Stable |
| Install | `randoli install` | Applies the chart from `values.yaml` with the built-in Helm library; server-side validation, confirmation, health check at the end | Yes, after you confirm | Experimental |
| Upgrade | `randoli upgrade` | Runs the pre-upgrade checks, then upgrades the release the same way | Yes, after you confirm | Experimental |
| AI assistant | `randoli mcp` | An MCP server so an assistant such as Claude can run all of the above; read-only unless started with `--allow-changes` | Only with `--allow-changes` and a confirmation | Experimental for install and upgrade |
| Self-update | `randoli self-update` | Replaces the binary with the latest verified release | The binary only | Stable |

## Recommended workflow

The value of the tool is in the checks: knowing what is in your cluster before you install, getting a
configuration that matches it, and confirming that an install or upgrade came out healthy. Those steps are the
same however the chart is applied, and we recommend everyone uses them.

```
pre-install-check  ->  plan  ->  apply  ->  post-install-check
                                   |
     later:  pre-upgrade-check  ->  apply  ->  post-install-check
```

- **For production, apply with GitOps.** Commit the `values.yaml` from `randoli plan` and let Argo CD, Flux or
  your pipeline install the chart, so the change is reviewed, versioned and repeatable. `plan` also writes the
  equivalent `helm` command.
- **For a trial or a non-production cluster, let the tool apply it.** `randoli install` and `randoli upgrade`
  do the apply step for you, with no `helm` binary needed. They are experimental, and if you run into any issue
  you can use `helm` instead. Use `--dry-run` first; it validates everything against the API server and creates nothing.
- **Checking an upgrade needs no commitment.** `pre-upgrade-check` and `post-install-check` read the Helm release
  that is already there, so they are a safe way to see whether you can upgrade, whichever way you installed.

## Contents

- [What it does](#what-it-does)
- [Recommended workflow](#recommended-workflow)
- [Install](#install)
- [Quick start](#quick-start)
- [Commands](#commands)
  - [pre-install-check](#randoli-pre-install-check)
  - [plan](#randoli-plan)
  - [install (experimental)](#randoli-install)
  - [pre-upgrade-check](#randoli-pre-upgrade-check)
  - [upgrade (experimental)](#randoli-upgrade)
  - [post-install-check](#randoli-post-install-check)
  - [mcp (use with an AI assistant)](#randoli-mcp)
  - [self-update](#randoli-self-update)
  - [version](#randoli-version)
- [OpenShift](#openshift)
- [Which chart version](#which-chart-version)
- [Permissions](#permissions)
- [Environment variables](#environment-variables)
- [Releases](#releases)

## Install

Linux and macOS (amd64 and arm64), one line:

```sh
curl -fsSL https://github.com/randoli/randoli-cli/releases/latest/download/install.sh | sh
randoli version
```

The script picks the right archive for your machine, verifies it against the release's `checksums.txt`,
and installs `randoli` to `/usr/local/bin`, or to `~/.local/bin` if that is not writable.

| Variable | Effect |
|---|---|
| `RANDOLI_VERSION=v0.2.0` | install this release instead of the latest (also how to install a pre-release) |
| `RANDOLI_INSTALL_DIR=/path` | install to this directory |

### Manual download

Download the archive for your platform from the [latest release](https://github.com/randoli/randoli-cli/releases/latest),
check it against `checksums.txt`, and put `randoli` on your PATH.

| Platform | Archive |
|---|---|
| Linux, amd64 | `randoli_linux_amd64.tar.gz` |
| Linux, arm64 | `randoli_linux_arm64.tar.gz` |
| macOS, Intel | `randoli_darwin_amd64.tar.gz` |
| macOS, Apple silicon | `randoli_darwin_arm64.tar.gz` |
| Windows, amd64 | `randoli_windows_amd64.zip` |
| Windows, arm64 | `randoli_windows_arm64.zip` |

Archive names carry no version, so these links always point at the newest stable release:

```sh
curl -fsSLO https://github.com/randoli/randoli-cli/releases/latest/download/randoli_linux_amd64.tar.gz
curl -fsSLO https://github.com/randoli/randoli-cli/releases/latest/download/checksums.txt
sha256sum --ignore-missing -c checksums.txt        # shasum -a 256 -c on macOS
tar xzf randoli_linux_amd64.tar.gz randoli && sudo mv randoli /usr/local/bin/
```

Pre-releases (versions such as `v0.2.0-rc.1`) are published here too but are never "latest". Install one
by its tag: `https://github.com/randoli/randoli-cli/releases/download/<tag>/<archive>`.

## Quick start

You need a kubeconfig that points at the target cluster. All commands use the current context; add
`--context <name>` or `--kubeconfig <path>` to choose another.

New install, applied with your own tooling (recommended for production):

```sh
randoli pre-install-check      # 1. what is already in the cluster
randoli plan                   # 2. answer a few questions; get values.yaml and the helm command
# 3. commit values.yaml and let Argo CD, Flux or your pipeline apply it, or run randoli-plan/install.sh
randoli post-install-check     # 4. confirm that everything came up
```

New install, applied by the tool (experimental; for trials and non-production clusters):

```sh
randoli pre-install-check
randoli plan
randoli install --dry-run      # validate with the API server, create nothing
randoli install                # shows what it will create, asks, installs, checks health
```

Upgrade:

```sh
randoli pre-upgrade-check      # can the installed release move to the new chart?
# apply with your own tooling, or: randoli upgrade (experimental)
randoli post-install-check     # confirm the result
```

## Commands

### randoli pre-install-check

A read-only scan of the cluster. It looks for node-exporter, kube-state-metrics, the Prometheus operator,
the OpenTelemetry Operator and existing collectors, other telemetry agents, Loki and Tempo, cert-manager,
StorageClasses, OpenShift security context constraints, and node capacity. It reports anything that could
get in the way of an install as a blocker, a warning or information.

It writes `pre-install-report.json` and `pre-install-report.md` to the current directory
(`--output-dir` changes that; `-o json` or `-o markdown` prints to standard output instead).

`randoli pre-install-check rbac` prints the minimal read-only ClusterRole the scan needs, for clusters where
you run it with a restricted account.

### randoli plan

Scans the cluster (or reads a saved report with `--from-report`), asks a few questions with sensible
defaults taken from what it found, shows a table of your selections, and asks you to confirm.

It writes `values.yaml` to the current directory, and the supporting files to `randoli-plan/`:

| File | Contents |
|---|---|
| `values.yaml` | the Helm values for the `randoli-agent` chart |
| `randoli-plan/install.sh` | the `helm upgrade --install` command, pinned to the chart version used |
| `randoli-plan/PLAN.md` | what was decided and what to do before installing (secrets to create, annotations to add) |
| `randoli-plan/answers.yaml` | your answers; run again with `--answers` for the same plan, no questions |
| `randoli-plan/pre-install-report.json` | the scan the plan is based on |

The questions cover which modules to install (observability, cost management, security, SRE agent), the
namespace and release name, the metrics backend, StorageClass, how to coexist with an existing
node-exporter or OpenTelemetry pipeline, and, for the SRE agent, the model provider and the secret it needs.
Things you must do before installing, such as creating that secret, are printed on screen as well as written
to `PLAN.md`.

Useful flags: `--yes` accepts every default, `--answers FILE` reads answers from a file,
`--from-report FILE` skips the cluster scan, `--chart-version X` plans for a specific chart, and
`--force` overwrites an earlier plan.

Metrics are always collected through OpenTelemetry. The plan never creates ServiceMonitors, PodMonitors or
scrape annotations for you.

### randoli install

**Experimental.** If you run into any issue, you can install with an equivalent `helm install` (the
`helm upgrade --install` command that `randoli plan` prints and writes to `randoli-plan/install.sh` does the same):
it applies the same `values.yaml`, and the checks work the same either way. For production we recommend applying
`values.yaml` with your own GitOps tooling (see Recommended workflow). `--dry-run` is always safe.

It installs the `randoli-agent` chart with the Helm library built into the tool, so no `helm` binary or
particular Helm version is needed.

```sh
randoli install --dry-run      # validate everything, create nothing
randoli install                # show what will be created, ask, install, wait, check health
randoli install --yes          # do not ask
```

It reads `values.yaml` and the release name and namespace from `randoli-plan/answers.yaml`, as written by
`randoli plan` (override with `--values`, `--release`, `--namespace`, `--answers`). It installs the chart
version the plan was made for, named in the header of `values.yaml`; `--chart-version` overrides that.

1. It checks the values against that chart's schema, and the prerequisites the plan listed (for the SRE agent,
   that its credentials secret exists; a missing one is a warning, since it can be created afterwards).
2. It runs a server-side dry run: the Kubernetes API server validates every object, and the tool lists what the
   chart would create. With `--dry-run` it stops here.
3. It asks for confirmation, naming the cluster context, release, namespace and chart version. Without a
   terminal it refuses unless `--yes` is given.
4. It installs, waits (`--timeout`, 10 minutes by default) until everything is ready, and finishes with the same
   health check as `post-install-check`. A failure prints what is wrong and where to look.

The release is an ordinary Helm release: `helm list`, `helm upgrade` and the other randoli commands see it. If
it already exists, the command says so and points to `randoli upgrade`.

### randoli pre-upgrade-check

Finds the installed `randoli-agent` Helm release and says whether it is safe to upgrade to the latest
published chart (or the one you name with `--chart-version`).

```sh
randoli pre-upgrade-check
randoli pre-upgrade-check -n randoli-agents --release randoli-agent
randoli pre-upgrade-check -f values.yaml      # the values file you installed with (optional)
```

| Check | What it looks at |
|---|---|
| Existing release | the release is deployed, not failed or stuck in a pending operation |
| Version | the path from the installed chart to the target; a downgrade fails, a major version change warns |
| Previous values | the values carried forward: those stored in the release, or your file if you pass `--values` |
| Values file vs release | a difference between your file and what the release was installed with, by key |
| Values match new chart | settings the new chart no longer accepts, when the chart publishes a values schema |
| StorageClasses | classes named in your values still exist |
| Cluster | blockers and warnings from the same scan as `pre-install-check` |

It ends with the `helm upgrade` command to run, and exits with an error if any check fails. It is read-only and
works the same whoever then applies the upgrade: `randoli upgrade`, `helm`, or your GitOps tooling.

### randoli upgrade

**Experimental.** If you run into any issue, you can upgrade with `helm upgrade`, using the same chart version and
`values.yaml`; `randoli pre-upgrade-check` and `randoli post-install-check` work the same either way. For
production we recommend applying the upgrade with your own GitOps tooling (see Recommended workflow). `--dry-run`
is always safe.

```sh
randoli upgrade --dry-run
randoli upgrade                       # re-apply the release's own values to the new chart
randoli upgrade -f values.yaml        # apply a values file
```

It runs the checks from `pre-upgrade-check` first and stops if one fails (`--force` overrides), validates the new
chart with a server-side dry run, shows what will change, asks, waits, and finishes with the health check. The
values applied are exactly the ones you give with `--values`, or, without it, the values stored in the release;
nothing is merged behind your back. It upgrades to the latest published chart, or `--chart-version`.

### randoli post-install-check

Run it after any install or upgrade, however it was applied (`randoli install`, `helm`, Argo CD, Flux). `post-upgrade-check` is an alias; it is the same check.

It waits for the release to come up (5 minutes by default; `--timeout 0` looks once) and checks that the Helm
release is deployed, every Deployment, DaemonSet and StatefulSet is ready and not mid-rollout, no pod is
crash-looping, failing to pull its image, out of memory or unschedulable (with the reason), and every volume
claim is bound. It exits with an error if anything fails.

### randoli mcp

Runs a [Model Context Protocol](https://modelcontextprotocol.io) server on standard input and output, so an AI
assistant can drive the tool. It uses your kubeconfig like every other command.

```sh
claude mcp add randoli -- randoli mcp                   # read-only
claude mcp add randoli -- randoli mcp --allow-changes   # may also install and upgrade (experimental)
```

For Claude Desktop, add `{"mcpServers": {"randoli": {"command": "randoli", "args": ["mcp"]}}}` to its configuration.

| Tool | Does | Changes the cluster |
|---|---|---|
| `pre_install_check` | scans for existing observability tooling; returns findings and the report | no |
| `plan` | values.yaml, the install command and what to do first, from the scan and the `answers` given | no |
| `pre_upgrade_check` | the pre-upgrade checks for the installed release | no |
| `post_install_check` | the health check, waiting up to `timeout_seconds` | no |
| `install` | dry run by default; a real install needs `dry_run: false` and `confirm: true` | only with `--allow-changes` |
| `upgrade` | same rules as `install`, after the pre-upgrade checks | only with `--allow-changes` |

`install` and `upgrade` are experimental. The assistant is told so, that `helm` is the fallback, and to recommend GitOps with the plan's
`values.yaml` for production. The server is read-only unless started with `--allow-changes`; even then every
change needs an explicit `confirm`, and the assistant is told to ask you first, naming the context, release,
namespace and chart version. The assistant never handles secret values: the plan lists the secrets you create
yourself.

### randoli self-update

Replaces the binary with the latest stable release, after verifying it against `checksums.txt`.
`--check` only reports whether a newer release exists, and `--to v0.2.0` installs a specific release.

When you run any other command, the tool checks at most once a day whether a newer release exists and prints
a single line if one does. It never blocks or fails the command.

### randoli version

Prints the CLI version and the chart version built in.

## OpenShift

Randoli is installed on OpenShift through Operator Hub, with an install customized for OpenShift; the upstream Helm
chart is not supported there. On an OpenShift cluster `randoli plan` and `randoli install` stop and point you to
Operator Hub, and `randoli pre-install-check` still runs and tells you the same. `pre-upgrade-check` and
`post-install-check` look for a Helm release, which an Operator Hub install does not have, so they do not apply.

## Which chart version

The tool is not tied to one chart release. `plan` and `pre-upgrade-check` look up the newest stable
`randoli-agent` chart at https://helm.randoli.io when they run, and check the values they generate against
that chart's values schema when it publishes one. If the chart no longer accepts something the tool
generates, it stops and tells you to run `randoli self-update` instead of writing wrong values. If the chart
repository cannot be reached, it uses the chart built into the tool and says so.

## Permissions

**Checks and plan:** read-only. The tool lists and reads nodes, services, workloads, StorageClasses, Helm release
Secrets, pods, volume claims and events, plus the Prometheus, OpenTelemetry and OpenShift resources it looks for.
`randoli pre-install-check rbac` and `randoli pre-upgrade-check rbac` print the exact ClusterRoles.

`pre-upgrade-check` and `post-install-check` read Helm's release Secrets to find the installed version and
the values it was installed with. Pass `--namespace` to look in one namespace only.

**Install and upgrade:** these also create and update what the chart creates, which is broad (namespaces,
workloads, RBAC, CRDs, secrets), so they need the rights `helm install` needs. If you would rather not give a
tool that access, run the checks with the read-only role and apply the chart through GitOps.

## Environment variables

| Variable | Effect |
|---|---|
| `RANDOLI_NO_UPDATE_CHECK=1` | turn off the daily check for a newer release |
| `RANDOLI_OFFLINE=1` | do not contact the chart repository; use the chart built into the tool |
| `RANDOLI_CHART_REPO` | chart repository to use instead of https://helm.randoli.io, for a mirror |
| `RANDOLI_CHART_CACHE` | schema cache directory; `-` disables the cache |
| `RANDOLI_RELEASES_URL` | where releases are looked up, for a mirror |
| `NO_COLOR=1` | plain output without colors |

The update check is also off in CI, when standard error is not a terminal, and in local builds.

## Releases

Every release has the six archives, `checksums.txt` and `install.sh`. Versions follow `vMAJOR.MINOR.PATCH`;
`-rc.N` versions are pre-releases for testing and are not offered by `self-update` or the install script
unless you ask for them by tag.
