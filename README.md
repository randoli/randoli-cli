# randoli

`randoli` is the command line tool for installing and upgrading the Randoli dataplane on a Kubernetes
cluster. It checks the cluster before an install, works out the right Helm values for it, checks an
existing install before an upgrade, and confirms afterwards that everything came up.

It never changes your cluster. It reads, plans and reports, and you run `helm` yourself.

**Latest release: https://github.com/randoli/randoli-cli/releases/latest**

This repository only hosts the released binaries and this documentation. Releases are built and
published automatically from Randoli's source repository.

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

You need a kubeconfig that points at the target cluster, and `helm` to run the install.

```sh
randoli pre-install-check      # 1. scan the cluster for existing observability tooling
randoli plan                   # 2. answer a few questions; get values.yaml and the helm command
sh randoli-plan/install.sh     # 3. install with helm (or run the helm command it printed)
randoli post-install-check     # 4. confirm that everything came up
```

To upgrade an existing install:

```sh
randoli pre-upgrade-check      # is the installed release ready for the new chart?
helm upgrade ...               # the command it prints
randoli post-install-check     # confirm the result
```

All commands use your current kubeconfig context. Add `--context <name>` to pick another, or
`--kubeconfig <path>`.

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

It ends with the `helm upgrade` command to run, and exits with an error if any check fails.

### randoli post-install-check

Run it after `helm install` or `helm upgrade`. `post-upgrade-check` is an alias; it is the same check.

It waits for the release to come up (5 minutes by default; `--timeout 0` looks once) and checks that the Helm
release is deployed, every Deployment, DaemonSet and StatefulSet is ready and not mid-rollout, no pod is
crash-looping, failing to pull its image, out of memory or unschedulable (with the reason), and every volume
claim is bound. It exits with an error if anything fails.

### randoli self-update

Replaces the binary with the latest stable release, after verifying it against `checksums.txt`.
`--check` only reports whether a newer release exists, and `--to v0.2.0` installs a specific release.

When you run any other command, the tool checks at most once a day whether a newer release exists and prints
a single line if one does. It never blocks or fails the command.

### randoli version

Prints the CLI version and the chart version built in.

## Which chart version

The tool is not tied to one chart release. `plan` and `pre-upgrade-check` look up the newest stable
`randoli-agent` chart at https://helm.randoli.io when they run, and check the values they generate against
that chart's values schema when it publishes one. If the chart no longer accepts something the tool
generates, it stops and tells you to run `randoli self-update` instead of writing wrong values. If the chart
repository cannot be reached, it uses the chart built into the tool and says so.

## Permissions

The tool only lists and reads: nodes, services, workloads, StorageClasses, Helm release Secrets, pods,
volume claims and events, plus the Prometheus, OpenTelemetry and OpenShift resources it looks for.
`randoli pre-install-check rbac` and `randoli pre-upgrade-check rbac` print the exact ClusterRoles.

`pre-upgrade-check` and `post-install-check` read Helm's release Secrets to find the installed version and
the values it was installed with. Pass `--namespace` to look in one namespace only.

## Environment variables

| Variable | Effect |
|---|---|
| `RANDOLI_NO_UPDATE_CHECK=1` | turn off the daily check for a newer release |
| `RANDOLI_OFFLINE=1` | do not contact the chart repository; use the chart built into the tool |
| `RANDOLI_RELEASES_URL` | where releases are looked up, for a mirror |
| `NO_COLOR=1` | plain output without colors |

The update check is also off in CI, when standard error is not a terminal, and in local builds.

## Releases

Every release has the six archives, `checksums.txt` and `install.sh`. Versions follow `vMAJOR.MINOR.PATCH`;
`-rc.N` versions are pre-releases for testing and are not offered by `self-update` or the install script
unless you ask for them by tag.
