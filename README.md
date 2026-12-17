# kannich-forgejo-action

A [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/) action for running [Kannich](https://kannich.dev) build executions with automatic caching. For GitHub Actions, use [kannich-action](https://github.com/derkork/kannich-action) instead.

## How it works

The job runs on a normal image with Node.js, which the cache steps need. Kannich itself runs in a `docker://` step from the Kannich image, with the job's workspace mounted. There is no `kannichw` and no nested Docker container, and the Kannich image is cached on the runner's Docker daemon after the first pull.

1. Restore the Kannich cache with `actions/cache/restore`.
2. Run each execution in a container from the Kannich image.
3. Save the cache with `actions/cache/save` if the run changed it, also when the build failed.

## Prerequisites

- **Privileged containers.** Kannich needs overlay mounts, so the runner must start containers privileged: `privileged: true` in the `container:` section of the runner's config file. A workflow can't request it itself, the runner silently drops `--privileged` from `container.options`.
- **Docker backend.** The runner has to run jobs in Docker (a label like `docker:docker://<image>`). LXC and host labels don't support `docker://` steps.
- **Node.js in the job image.** `actions/cache` is a JavaScript action. Most labels' default images (e.g. `node:*` or the `ubuntu-*` act images) have it.
- **Actions cache enabled** on the runner (`cache: enabled: true`, the default) and reachable from job containers.

## Basic usage

```yaml
jobs:
  build:
    runs-on: docker
    steps:
      # always pin actions to a SHA hash to mitigate against supply chain attacks
      - uses: https://github.com/actions/checkout@34e114876b0b11c390a56381ad16ebd13914f8d5 # v4

      - uses: https://github.com/derkork/kannich-forgejo-action@4f9aa4e350d4360cf201705160ad816a806cc0a3 # v1.1.0
        with:
          image: derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
          executions: |
            build
            test
```

Each line of `executions` is a separate Kannich call. If one execution fails, the following ones are skipped.

Forgejo resolves short action names like `actions/checkout` against the instance's `DEFAULT_ACTIONS_URL` (usually `https://data.forgejo.org`), so use full URLs for actions hosted elsewhere.

## Inputs

| Input        | Required | Default          | Description                                                                                                                                            |
|--------------|----------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `image`      | yes      | -                | The Kannich Docker image to use. Accepts tag notation (`derkork/kannich:0.12.1-0.10.1`) and digest notation (`derkork/kannich@sha256:...`).            |
| `executions` | yes      | -                | Executions to run, one per line. Each non-empty line is passed as arguments to Kannich.                                                                |
| `cache-dir`  | no       | `.kannich-cache` | Directory for the Kannich dependency cache, relative to the workspace. It must be inside the workspace, the Kannich step only sees the workspace.      |
| `env`        | no       | -                | Extra environment variables in `KEY=VALUE` format, one per line. Use this for Kannich configuration variables or any variables your kannichfile needs. |

## Pinning the image

Always pin `image` to a specific version rather than using `:latest`, so your builds are repeatable. To mitigate against supply chain attacks, we recommend using a sha256 digest:

```yaml
image: derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
```

Using a version tag is also acceptable if you prefer readable version numbers:

```yaml
image: derkork/kannich:0.12.1-0.10.1
```

Note that the runner never updates an image it has already pulled, so a moving tag stays at whatever version was pulled first.

## Caching

The action saves and restores the Kannich build cache between runs using `actions/cache`. The cache is keyed by operating system and accumulates over time - there is no need to hash dependency files because Kannich will re-fetch anything that is missing. The cache is saved only when the run added or changed something in it (checked by comparing file names, sizes and modification times before and after the run), and also when the build fails. Runs that change nothing skip the upload.

The cache directory lives inside the workspace (`.kannich-cache` by default). If your kannichfile looks at untracked files in the checkout, exclude it there.

## Passing environment variables

Use the `env` input to pass any additional environment variables to Kannich:

```yaml
- uses: https://github.com/derkork/kannich-forgejo-action@4f9aa4e350d4360cf201705160ad816a806cc0a3 # v1.1.0
  with:
    image: derkork/kannich@sha256:<digest>
    executions: build
    env: |
      MY_CUSTOM_VAR=some-value
      MY_SECRET=${{ secrets.MY_SECRET }}
```

Lines starting with `#` and empty lines are ignored. The variables are written to `$GITHUB_ENV`, so later steps of the job see them too.
