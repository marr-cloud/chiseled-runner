# Building and extending

## Build locally

```bash
# find the runner version and its checksums
v=2.338.2
sha_amd64=$(curl -fsSL https://github.com/actions/runner/releases/download/v$v/actions-runner-linux-x64-$v.tar.gz | sha256sum | cut -d' ' -f1)
sha_arm64=$(curl -fsSL https://github.com/actions/runner/releases/download/v$v/actions-runner-linux-arm64-$v.tar.gz | sha256sum | cut -d' ' -f1)

docker buildx build \
  --build-arg UBUNTU_RELEASE=noble \
  --build-arg RUNNER_VERSION=$v \
  --build-arg RUNNER_SHA256_AMD64=$sha_amd64 \
  --build-arg RUNNER_SHA256_ARM64=$sha_arm64 \
  --target slim -t chiseled-runner:noble .
```

`--target docker` adds the Docker CLI; `--target full` is plain Ubuntu with the packages in `packages/full.txt` (see [below](#when-chisel-is-not-enough)); `--target build` adds the C toolchain listed in `slices/<release>-build.txt` (cut separately and copied over the slim image; on 24.04 `make` comes from a slice definition the build adds, the same one 26.04 ships, and on both the gcc slice is given `lto-wrapper`, without which Rust's default linker fails). Other build arguments: `NODE_VERSIONS` (`"24"`; `"20 24"` brings Node 20 back, about +100 MB, for GitHub Enterprise Server versions that still run `node20` actions on Node 20, and is required to build runners older than 2.338.0), `CHISEL_VERSION`, `GO_IMAGE` and `DOCKER_CLI_IMAGE` (any image reference; by default the Go, Ubuntu and Docker CLI base images are pinned by digest in the `Dockerfile` and Dependabot bumps them), and `UBUNTU_MIRROR` (default `http://archive.ubuntu.com/ubuntu/`): the Ubuntu archive chisel and the build's apt download from, e.g. `http://azure.archive.ubuntu.com/ubuntu/` (what CI uses) or a local mirror. It must be a plain `http://host[:port]/path/` URL: no `https` (the build's apt runs before CA certificates are installed; the signatures below are what protect the packages) and no credentials (build arguments are recorded in the published provenance). chisel still takes arm64 packages from `ports.ubuntu.com`, but on an arm64 build host the build's own apt for `resolute` uses the mirror, so it needs arm64 there. Packages are checked against the archive's signed `InRelease` either way: a mirror cannot alter them, but a stale one can hold back updates, security updates included. `UBUNTU_ARCHIVE_STATE` is any string that identifies the archive's state: when it changes, the package cut is redone instead of coming from the build cache. CI passes a hash of the suites' `InRelease` dates, so a build picks up Ubuntu's updates as soon as they are published and still reuses the cache while nothing changed; with a long-lived local cache, pass something like `$(date +%F)`.

## Add tools

Tools come from `slices/<release>.txt`, one chisel slice per line. Find slice names in [chisel-releases](https://github.com/canonical/chisel-releases) (`slices/<package>.yaml`) and add them, for example `gawk_bins` or `zip_bins`, then rebuild. One slice per line, comments only on their own lines. If a package has no slice you need, you can contribute one upstream, or copy the files from the release's package in the `rootfs` stage, as the Dockerfile does for `git-submodule`. Packages added as slices show up in `/var/lib/dpkg/status.d/` automatically.

## End-to-end check

Before publishing, CI starts every freshly built amd64 image as an ephemeral runner of this repository and runs a real job on it (the `e2e` job in `build.yml`):

- a JavaScript action that declares `node20`, which must run on Node 24;
- `hashFiles()`, `actions/setup-node` and `actions/setup-python` writing to the tool cache (and Python's `sqlite3`, `ctypes`, `lzma`... importing), and `git submodule`;
- no runner credentials visible to job steps;
- on `-docker` images: `docker run hello-world` and a bind mount of `$GITHUB_WORKSPACE`;
- on `-build` images: a Rust crate with C code (the `cc` crate) built with `cargo`, and this repository's Go tests with `-race`.

The runner's only label is `ghr-e2e-<random>-<release>-<variant>`, and the image job passes only if the runner's log shows it ran *that* variant's `e2e` job and the job succeeded. The step summary reports seconds from container start to "Listening for Jobs" and to the job being picked up.

How the credentials are kept apart:

- The GitHub App key and installation token never enter the container. The image job mints an installation token, uses it to get a registration token (valid one hour, good only for registering runners), revokes it, and passes only the registration token as `RUNNER_TOKEN`. Afterwards it deletes the runner through the API with a fresh token if it is still registered.
- The image job has no registry credentials and only `contents: read`. A separate `publish` job, which needs both `image` and `e2e`, rebuilds from the image job's build cache, pushes and attests on another VM. Before them, a `shared` job builds `slim` once per release so the image jobs reuse its stages from the cache; PRs skip it and only read main's cache.
- On `-docker` variants the job has the host's Docker socket, which is root on that VM, as it is on any host you give the socket to. There it can read the registration token, and the App key the image job used. That is acceptable here because only code that already has write access to this repository runs in these jobs (fork and Dependabot PRs skip them), but a compromised dependency of the job would reach them.
- On `-full` the e2e runner starts with `RUN_AS_ROOT=true`, as a migrated myoung34 setup would, so the job is root in its container and can read the registration token from `/proc` (not the App key, which never enters the container). The token only registers runners and expires within the hour.

### Setting it up in a fork or copy

1. Create a GitHub App (no webhook) with the repository permission **Administration: read and write**, and install it only on the repository.
2. Add the secret `E2E_APP_PRIVATE_KEY` (the `.pem`), and the variables `E2E_APP_CLIENT_ID` (the App's Client ID, on its settings page) and `E2E_ENABLED=true`.

Without `E2E_ENABLED=true` the e2e parts are skipped and the build behaves as before. They are always skipped for pull requests from forks and from Dependabot, which get no secrets.

### When it fails

- **The run ends cancelled, with "no runner will come for: `e2e (...)`".** An image job failed before its runner could take its job (a build or smoke-test failure, or the runner never got online), so the `cancel-orphans` job cancelled the run instead of leaving that job queued. The real error is in the failed `image` job.
- **Re-running.** *Re-run all jobs* always works and draws a new label. *Re-run failed jobs* also works when both an `image` job and its `e2e` job failed or were cancelled (the usual case): both re-run, with the same label. It does not when `image` failed after its `e2e` job had passed (for example in the cleanup step): the new runner waits for a job that is not re-run and fails after 15 minutes.

### By hand

To see a real job on a local build, register an ephemeral runner with a unique label against a repository you own and push a workflow with `runs-on: [self-hosted, <label>]`:

```bash
ACCESS_TOKEN=$(gh auth token) docker run --rm --init -e ACCESS_TOKEN \
  -e REPO_URL=https://github.com/OWNER/REPO -e LABELS=my-e2e -e EPHEMERAL=true \
  chiseled-runner:noble
```

It takes one job, then removes itself from the repository.

## When chisel is not enough

If your jobs need `apt` packages, a C++ compiler or `-dev` libraries, use the `-full` tags: plain Ubuntu with the same runner and `ghr`, `build-essential`, `pkg-config`, `python3` and the docker CLI (the package list is `packages/full.txt`). Jobs run as uid 1001, and the image's `sudo` never raises privileges. A workflow that runs `sudo apt-get install` (written for myoung34 or `ubuntu-latest`) has two options:

- **Start the runner with `RUN_AS_ROOT=true`.** Jobs run as root and `sudo apt-get install` works on the first run, as on myoung34, with the same exposure (see [Security](Security.md)). The image keeps its package lists (about 50 MB), so no `apt-get update` is needed first. They date from the image build, rebuilt weekly: if an install fails with `404 Not Found` because a package was updated since, run `sudo apt-get update` first.
- **Add the packages to your own image** and keep jobs at uid 1001:

```dockerfile
FROM meitrix8208/chiseled-runner:noble-full
RUN apt-get update  && apt-get install -y --no-install-recommends libpq-dev protobuf-compiler  && rm -rf /var/lib/apt/lists/*
```

### Stop running jobs as root

Once a migrated workflow passes with `RUN_AS_ROOT=true`, you can move its packages into the image and drop root without editing the workflow:

1. Collect the packages its `sudo apt-get install` lines name, and install them in an image built `FROM` `-full`, as above.
2. Run that image without `RUN_AS_ROOT`.

As uid 1001, the image's `sudo` lets `apt-get update` pass, and `apt-get install` too when every package it names is already installed ("already installed: ..."): held packages count, `pkg=version` must match the installed version, and a local `.deb` must match the installed package and version. A package you missed fails the job with a message naming it, instead of installing silently as root.

Keep the image's entrypoint and do not set `USER`: the container starts as root so that `ghr` can keep the credentials away from jobs, and runs the runner as uid 1001 itself. If a package you add ships setuid binaries, remove the bits (`find / -xdev -perm /6000 -type f -exec chmod ug-s {} +`) unless your jobs should be able to get root.

The `full` target builds like the others (`--target full`); it runs `apt-get` on the target platform, so an arm64 build on an amd64 host goes through QEMU and takes several minutes.

## Tests

```bash
go vet ./... && go test -race ./...
```

The tests cover configuration, the GitHub API client (including a real RS256 verification of the App JWT), and the whole lifecycle against a fake `Runner.Listener`: registration, signal forwarding, deregistration, restart codes, secret scrubbing.
