# shared-workflows

Reusable GitHub Actions workflows for my repos.

The check workflows (`compose-config`, `go-test`, `go-lint`, `playwright` and
`kustomize-check`) skip their jobs on pushes to the default branch. Nearly
every push there merges a PR whose run already passed, so running them again
only spends Actions minutes (GitHub bills each job as at least a whole minute).
They still run on PRs, on `schedule` and on `workflow_dispatch`. Pass
`run-on-default-branch: true` to run them on those pushes too, e.g. in a repo
that takes direct pushes to main. A skipped job costs nothing, and callers can
keep their `push: branches: [main]` triggers: `docker-image` and the release
workflows still need them.

Every workflow takes a `runner` input (default `ubuntu-latest`), the label
that all of its jobs run on. The private app repos pass their own self-hosted
runner scale set on k8s-ci (`runner: ci-<repo>`), so their CI doesn't use
hosted Actions minutes. Each repo has its own scale set, because runners on a
personal account belong to one repo. Public repos should keep the default: a
self-hosted runner there would run code from anyone's pull request.

## compose-config

Runs `docker compose config` on every tracked Compose file, so a PR that breaks
a file's syntax, schema or variable interpolation fails CI.

- Each directory's base file (`compose.yaml`, `docker-compose.yml`, ...) is
  checked as a project, which picks up any `*override*` file beside it.
- Files under `.github/` are skipped, so a workflow named `compose.yml` is
  not mistaken for one.
- Other Compose files are checked on their own, or as an overlay on the base
  file if they don't stand alone.
- Every tracked `.env.example` is copied to `.env` first, standing in for the
  untracked secrets file. A directory without one gets an empty `.env`.

It doesn't pull images or start containers, so it won't catch problems that
only show at runtime.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  compose:
    uses: tkightly/shared-workflows/.github/workflows/compose-config.yml@v1.1.0
```

## go-test

Unit tests for a Go module. Fails if `go mod tidy` would change `go.mod` or
`go.sum`, then runs `go vet ./...` and `go test -race ./...`. Go's version is
read from `go.mod`, and modules and the build cache are cached.

| Input | Default | |
|---|---|---|
| `working-directory` | `.` | Holds `go.mod` |
| `go-version-file` | `<working-directory>/go.mod` | |
| `race` | `true` | Run with the race detector |
| `test-flags` | `""` | Extra `go test` flags, e.g. `-short` or `-tags=integration` |
| `timeout-minutes` | `15` | |
| `run-on-default-branch` | `false` | Also run on pushes to the default branch |

```yaml
jobs:
  go:
    uses: tkightly/shared-workflows/.github/workflows/go-test.yml@v1.2.0
```

For a repo with several modules, use a matrix over `working-directory`.

## go-lint

Static checks for a Go module: `golangci-lint run ./...` with the repo's own
`.golangci.yml` (enable `gosec` there for security linting), then
`govulncheck ./...`, which fails on known vulnerabilities the code can
actually reach, including in the standard library. Go's version is read from
`go.mod` and used exactly (`GOTOOLCHAIN=local`), so keep its `go` line on a
patched release.

| Input | Default | |
|---|---|---|
| `working-directory` | `.` | Holds `go.mod` |
| `go-version-file` | `<working-directory>/go.mod` | |
| `golangci-lint-version` | `v2.15.0` | |
| `govulncheck-version` | `v1.9.0` | |
| `timeout-minutes` | `15` | |
| `run-on-default-branch` | `false` | Also run on pushes to the default branch |

```yaml
jobs:
  lint:
    uses: tkightly/shared-workflows/.github/workflows/go-lint.yml@v1.4.0
    with:
      working-directory: api
```

Run it on a weekly `schedule` too, so newly published vulnerabilities fail the
build even without code changes.

## playwright

Runs a repo's Playwright tests inside the official `mcr.microsoft.com/playwright`
image, so the browsers always match and nothing needs installing.

Pass the image as `image`, pinned to the lockfile's `@playwright/test` version.
The job fails early if the two differ, and `tkightly/renovate-config` bumps
both in the same PR. Without `image`, an extra job reads the version from the
lockfile first; it takes seconds but GitHub bills it as a whole minute on every
run.

With `snapshot-path` set, PRs from the repo's own branches (Renovate's
included) run with `--update-snapshots=changed` and commit any changed
screenshots back to the branch as `github-actions[bot]`, so UI changes show up
as image diffs in the PR. That push can't run workflows itself (GitHub creates
a run for it that waits for approval and never starts; ignore it), so the job
then re-runs the suite against the snapshots it just committed, which catches
flaky screenshots, and reports the result as a `Playwright snapshots` commit
status on the new commit, which shows on the PR. Everything else (scheduled
runs, fork PRs, and pushes to main with `run-on-default-branch`) compares
against the committed snapshots and fails on a difference. On failure the HTML
report and test results are uploaded.

The calling job needs `contents: write` and `statuses: write`. Don't put
`concurrency` on the calling job; keep it at the caller's workflow level.

| Input | Default | |
|---|---|---|
| `working-directory` | (required) | Holds `package.json`, the lockfile and the Playwright config |
| `snapshot-path` | `""` | Committed snapshots, from the repo root. Empty: only compare |
| `node-version` | `26` | |
| `image` | `""` | e.g. `mcr.microsoft.com/playwright:v1.65.0-resolute`. Must match `@playwright/test` in the lockfile. Empty: read it from the lockfile in an extra job |
| `image-flavor` | `resolute` | Ubuntu release of the image when `image` is empty. Snapshots render differently on each, so keep any local Docker runs on the same one |
| `go-version-file` | `""` | Set up Go first, for suites whose web servers run Go |
| `setup` | `""` | Shell run from the repo root before the tests; export variables via `$GITHUB_ENV` |
| `timeout-minutes` | `30` | |
| `run-on-default-branch` | `false` | Also run on pushes to the default branch |

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  e2e:
    uses: tkightly/shared-workflows/.github/workflows/playwright.yml@v1.3.0
    permissions:
      contents: write
      statuses: write
    with:
      working-directory: web
      snapshot-path: web/e2e/__screenshots__
      image: mcr.microsoft.com/playwright:v1.65.0-resolute
```

The playwright config should treat `CI` as "rendering matches the baselines":
either skip snapshot comparison locally (`ignoreSnapshots: !process.env.CI`)
or run locally in the same image. Renovate needs
`gitIgnoredAuthors: ["41898282+github-actions[bot]@users.noreply.github.com"]`
(in `tkightly/renovate-config`), or it treats a branch with a snapshot commit
as edited and stops updating it.

## docker-image

Builds a Docker image and pushes it to `ghcr.io/<owner>/<image>`, so servers
pull a finished image instead of building it themselves. PRs only build the
image, to check it still does. Pushes publish it, tagged:

- `latest` from the default branch, which is what a server deploying main pulls
- `sha-<commit>` for every build, to pin or roll back to an exact one
- `<branch>` from other branches
- `1.2.3` and `1.2` from `v1.2.3` git tags, or from the `version` input

Before anything is pushed, the image is built for the first of `platforms`
and scanned with [Trivy](https://trivy.dev) for vulnerabilities of a
`trivy-severity` level that have a fix (all of them, with
`trivy-ignore-unfixed: false`). PRs are scanned too. Findings are a warning
on the run, with details in the job's log and summary, and the image is
still pushed; set `trivy-fail: true` to fail the job and push nothing instead. To accept one, list its CVE ID
in a `.trivyignore` at the repo root, with a comment saying why.

Layers are cached in the GitHub Actions cache, one scope per image. The image
is labelled with its source repo, so GHCR links the package to the repo and
it takes the repo's visibility: images from private repos are private.

The calling job needs `packages: write`.

| Input | Default | |
|---|---|---|
| `image` | repo name | Name under `ghcr.io/<owner>/`. Set it for repos with several images |
| `context` | `.` | Build context, from the repo root |
| `dockerfile` | `<context>/Dockerfile` | From the repo root |
| `target` | last stage | |
| `build-args` | `""` | One `KEY=value` per line |
| `version` | `""` | Semver version to tag `1.2.3` and `1.2`, e.g. release-please's `tag_name`. Empty: only on `v*` tag runs |
| `platforms` | `linux/amd64` | Anything else sets up QEMU, which is much slower |
| `trivy-severity` | `CRITICAL,HIGH` | Severities the scan reports |
| `trivy-ignore-unfixed` | `true` | Don't report vulnerabilities with no fix yet |
| `trivy-fail` | `false` | Fail the job and skip the push on findings, instead of warning |
| `timeout-minutes` | `30` | |

Outputs `image` (without a tag) and `digest`.

```yaml
name: Image

on:
  pull_request:
  push:
    branches: [main]
    tags: ["v*"]

jobs:
  image:
    uses: tkightly/shared-workflows/.github/workflows/docker-image.yml@v1.1.0
    permissions:
      contents: read
      packages: write
```

For a repo with several images, use a matrix:

```yaml
jobs:
  image:
    strategy:
      matrix:
        include:
          - { image: movie-tracker-api, context: backend }
          - { image: movie-tracker-web, context: web }
          - { image: movie-tracker-migrate, dockerfile: deploy/migrate/Dockerfile }
    uses: tkightly/shared-workflows/.github/workflows/docker-image.yml@v1.1.0
    permissions:
      contents: read
      packages: write
    with:
      image: ${{ matrix.image }}
      context: ${{ matrix.context || '.' }}
      dockerfile: ${{ matrix.dockerfile || '' }}
```

Then in the server's Compose file, replace `build:` with
`image: ghcr.io/tkightly/<image>:latest`. Pulling a private image needs a
classic token with only `read:packages`, as a `ghcr.io` registry in Arcane or
via `docker login ghcr.io`.

## deploy-tag

For an app whose Argo CD Application tracks the repo's default branch. An app
that tracks release tags (`targetRevision: "*"`) bumps `newTag` in the release
PR instead: see [Deploying release tags](#deploying-release-tags).

Deploys a release: after its images are pushed, sets `newTag` on the matching
`images:` entries in a kustomize overlay, in a PR that it merges itself (the
default branch only takes PRs). Argo CD then rolls it out. Only runs on the
default branch.

- All the images in `images` get the same tag in one PR, so a multi-image app
  never runs a mix of old and new.
- The PR applies to the branch tip, not the built commit, and bumps run one
  at a time per overlay, so an older release never replaces a newer one.
- The edit is done with `yq`, which keeps the file's comments. Each image
  needs exactly one `images:` entry with that `name`, or the job fails
  without changing anything. Images already at the tag are left alone.
- Branch, commit and PR are made with the workflow's `GITHUB_TOKEN`, so they
  don't start any workflows: no rebuild or second release, and no CI on the
  bump PR.

The repo needs **Settings → Actions → General → Allow GitHub Actions to create
and approve pull requests** turned on (release-please needs it too), and the
calling job needs `contents: write` and `pull-requests: write`.

| Input | Default | |
|---|---|---|
| `images` | `ghcr.io/<owner>/<repo>` | The `images[].name` entries to update, one per line |
| `tag` | `sha-<commit>` | Usually release-please's `version` output, e.g. `1.2.3` |
| `kustomization` | `deploy/overlays/int/kustomization.yaml` | From the repo root |
| `merge` | `true` | `false` leaves the PR open for a person to merge |

Outputs `pr`, the PR's URL (empty if the overlay already had the tag).

The overlay lists each image as written in the base, which leaves it untagged:

```yaml
# deploy/overlays/int/kustomization.yaml
images:
  - name: ghcr.io/tkightly/my-app   # set by deploy-tag on each release
    newTag: 1.2.3
```

Only releases deploy: build and deploy in the release workflow, after
release-please (see below). Ordinary merges to main still build `latest` and
`sha-<commit>`, but nothing deploys those.

```yaml
jobs:
  release:
    uses: tkightly/shared-workflows/.github/workflows/release-please.yml@v1.6.0
    permissions:
      contents: write
      pull-requests: write

  image:
    needs: release
    if: needs.release.outputs.release_created == 'true'
    uses: tkightly/shared-workflows/.github/workflows/docker-image.yml@v1.6.0
    permissions:
      contents: read
      packages: write
    with:
      version: ${{ needs.release.outputs.tag_name }}

  deploy:
    needs: [release, image]
    uses: tkightly/shared-workflows/.github/workflows/deploy-tag.yml@v1.6.0
    permissions:
      contents: write
      pull-requests: write
    with:
      tag: ${{ needs.release.outputs.version }}
```

For several images, build them with a matrix and list them all in one
`deploy`, which waits for the whole matrix:

```yaml
  deploy:
    needs: [release, image]
    uses: tkightly/shared-workflows/.github/workflows/deploy-tag.yml@v1.6.0
    permissions:
      contents: write
      pull-requests: write
    with:
      tag: ${{ needs.release.outputs.version }}
      images: |
        ghcr.io/tkightly/movie-tracker-api
        ghcr.io/tkightly/movie-tracker-web
```

Renovate shouldn't also update these tags. The shared preset doesn't enable
its `kustomize` manager today; if that changes, disable it for
`ghcr.io/tkightly/**`.

## kustomize-check

Checks the Kubernetes manifests under `deploy/` (the `path` input), so a
Renovate image bump or a typo there fails CI instead of reaching Argo CD.
Renovate puts an image's compose and `deploy/` bumps in one PR, and without
this the only check on it was `compose-config`, which doesn't look at
`deploy/`.

- Renders every kustomization (the bases and the overlays) with
  `--load-restrictor LoadRestrictionsNone`, as Argo CD does.
- SOPS-encrypted secrets can't be decrypted in CI, so it renders a copy with
  each kustomization's `generators` (KSOPS) removed.
- Validates the output with kubeconform (`-strict`). It takes CRD schemas
  (Traefik, cert-manager) from the datreeio catalogue, and reports kinds with
  no schema anywhere rather than failing them. `kubernetes-version` defaults to
  `master`, the newest published schemas.
- Checks that every tagged image exists, with `docker buildx imagetools
  inspect`. It logs in to GHCR with `GITHUB_TOKEN` for our private images,
  so the caller grants `packages: read`. Untagged images in a base, which an
  overlay tags, are skipped.
- Skips an image of the repo owner's on ghcr.io whose tag is a version in
  `.release-please-manifest.json` that has no git tag yet. That is a merged
  release PR (see [Deploying release tags](#deploying-release-tags)) whose
  images the Release workflow is still building; it tags the release only
  once they exist, and Argo CD deploys tags, so nothing deploys without them.
  Skipping, rather than waiting for the build, keeps the check from billing
  runner minutes for it.

It doesn't start anything, so it won't catch an image that exists but
doesn't work.

| Input | Default | |
|---|---|---|
| `path` | `deploy` | |
| `kubernetes-version` | `master` | |
| `release-manifest` | `.release-please-manifest.json` | Versions not yet tagged are pending releases; empty skips nothing |
| `tag-prefix` | `v` | Prefix of the release tags |
| `run-on-default-branch` | `false` | Also run on pushes to the default branch |

```yaml
name: Kustomize

on:
  pull_request:
    paths: &paths
      - deploy/**
      - .github/workflows/kustomize.yml
  push:
    branches: [main]
    paths: *paths

permissions:
  contents: read

jobs:
  kustomize:
    uses: tkightly/shared-workflows/.github/workflows/kustomize-check.yml@v1.7.0
    permissions:
      contents: read
      packages: read
```

## release-please

Automates semver releases from [Conventional Commits](https://www.conventionalcommits.org/).
On every push to main, [release-please](https://github.com/googleapis/release-please)
works out the next version (`fix:` bumps the patch, `feat:` the minor and
`feat!:` or a `BREAKING CHANGE:` footer the major) and opens or updates a
release PR with that version and a `CHANGELOG.md`. When the PR is merged, the
next run tags `vX.Y.Z` and publishes the GitHub release. Commits that don't
follow the convention are left out of the changelog and don't bump anything.

The caller keeps two files at the repo root:

```jsonc
// release-please-config.json
{
  "packages": {
    ".": {
      "release-type": "go",          // or "simple", "node", ...
      "bump-minor-pre-major": true   // before 1.0.0, breaking changes bump the minor
    }
  }
}
```

```jsonc
// .release-please-manifest.json: the current version; release-please updates it
{ ".": "0.0.0" }
```

To pick the first version explicitly, put `Release-As: 0.1.0` in a commit
message footer.

| Input | Default | |
|---|---|---|
| `config-file` | `release-please-config.json` | |
| `manifest-file` | `.release-please-manifest.json` | |

Outputs `release_created`, `tag_name` and `version`, so later jobs can run
only when a release was published.

```yaml
on:
  push:
    branches: [main]

jobs:
  release:
    uses: tkightly/shared-workflows/.github/workflows/release-please.yml@v1.4.0
    permissions:
      contents: write
      pull-requests: write
```

The PRs, tags and releases are made with the workflow's `GITHUB_TOKEN`, and
GitHub doesn't start workflows for events that token causes. So the release
PR gets no CI checks (it only changes the changelog and version files), and
pushing the tag doesn't start `on: push: tags` workflows. To publish versioned
images, build them in the same workflow, passing the released version:

```yaml
jobs:
  release:
    uses: tkightly/shared-workflows/.github/workflows/release-please.yml@v1.5.0
    permissions:
      contents: write
      pull-requests: write

  image:
    needs: release
    if: needs.release.outputs.release_created == 'true'
    uses: tkightly/shared-workflows/.github/workflows/docker-image.yml@v1.5.0
    permissions:
      contents: read
      packages: write
    with:
      version: ${{ needs.release.outputs.tag_name }}
```

## pending-release

Tells whether a release is waiting to be published: the release-please
manifest names a version that has no tag yet. That is the case on the push
that merges a release PR, until release-please tags it. A release workflow
uses it to build the version's images before the tag exists.

| Input | Default | |
|---|---|---|
| `manifest-file` | `.release-please-manifest.json` | |
| `package` | `.` | The manifest's key |
| `tag-prefix` | `v` | |

Outputs `pending` (`"true"` or `"false"`), `version` (`1.2.3`) and `tag_name`
(`v1.2.3`). It's never pending off the default branch, or at `0.0.0` (a
manifest before the first release).

## Deploying release tags

An Argo CD Application can track a repo's latest release instead of its
default branch, with a semver range as its `targetRevision`:

```yaml
    targetRevision: "*"   # the highest vX.Y.Z tag; pre-releases are left out
```

Then the tag has to hold the manifests for its own release, images included,
and those images have to exist before the tag does. With `deploy-tag` the
`newTag` bump lands after the tag, so the tag would deploy the release before
it. Instead:

1. release-please bumps `newTag` in the release PR, as an
   [extra file](https://github.com/googleapis/release-please/blob/main/docs/customizing.md#updating-arbitrary-files)
   with the generic updater. Mark each line it should change:

   ```yaml
   # deploy/overlays/int/kustomization.yaml
   images:
     - name: ghcr.io/tkightly/my-app
       newTag: 1.2.3 # x-release-please-version
   ```

   ```jsonc
   // release-please-config.json
   {
     "packages": {
       ".": {
         "release-type": "simple",
         "extra-files": [
           { "type": "generic", "path": "deploy/overlays/int/kustomization.yaml" }
         ]
       }
     }
   }
   ```

2. The release workflow builds the images when a release is pending, and only
   then lets release-please tag it. If a build fails, nothing is tagged, and
   the next push to main tries again.

   ```yaml
   jobs:
     pending:
       uses: tkightly/shared-workflows/.github/workflows/pending-release.yml@v1.10.0

     image:
       needs: pending
       if: needs.pending.outputs.pending == 'true'
       uses: tkightly/shared-workflows/.github/workflows/docker-image.yml@v1.10.0
       permissions:
         contents: read
         packages: write
       with:
         version: ${{ needs.pending.outputs.tag_name }}

     # After the images on a release, straight away otherwise (image skipped).
     release:
       needs: [pending, image]
       if: ${{ !cancelled() && needs.pending.result == 'success' && needs.image.result != 'failure' }}
       uses: tkightly/shared-workflows/.github/workflows/release-please.yml@v1.10.0
       permissions:
         contents: write
         pull-requests: write
   ```

3. `kustomize-check` skips the pending release's images rather than failing
   on them (above); it needs no inputs for this.

Main names the new images from the moment the release PR is merged, a few
minutes before they exist, so nothing should deploy from main itself.

## gate

One check that passes only when every other check on a PR has passed, for a
repo's ruleset to require. GitHub's auto-merge (which Renovate turns on for
minor and patch bumps) waits only for required checks, and a required check
that never reports blocks the PR forever. Most repos' workflows are
path-filtered, so no fixed list of them can be required; the gate runs on
every PR and stands in for all of them.

- Waits `grace-seconds` for the other workflows the PR started to create
  their check runs, then looks every `poll-seconds` until every other check
  run and commit status on the head commit has finished, and nothing new has
  appeared since the previous look.
- Fails if any of them failed (anything but success, skipped or neutral, or a
  status that isn't success), naming them.
- Fails if no other check ran at all (Renovate's `renovate/*` statuses don't
  count), so a PR that nothing tested is never auto-merged.
- Re-running a failed check doesn't re-run the gate: re-run the gate too once
  the check passes.
- It holds a runner while it waits, so keep it on GitHub's hosted runner (the
  default) even in repos whose CI is self-hosted: on a self-hosted scale set
  it takes a slot from the checks it's waiting for, and they queue behind it.

In the repo's ruleset, require the check `gate / Gate` (source: GitHub
Actions), and turn on Settings → General → "Allow auto-merge".

| Input | Default | |
|---|---|---|
| `timeout-minutes` | `60` | Longer than the slowest other check |
| `grace-seconds` | `30` | Wait before the first look |
| `poll-seconds` | `20` | |
| `ignore` | | Other check or status names to leave out, one per line |

```yaml
name: Gate

on:
  pull_request:

permissions:
  contents: read

jobs:
  gate:
    uses: tkightly/shared-workflows/.github/workflows/gate.yml@v1.13.0
    permissions:
      checks: read
      statuses: read
```

## Versions

Releases are semver tags (`v1.2.3`), and a tag is never moved or deleted once
pushed, so a caller's pin always means the same code. Callers pin an exact
version. Bump the patch for fixes, the minor for new workflows or inputs, and
the major for anything that could start failing repos that pass today.

Releases are made by this repo's own `release-please` workflow
(`.github/workflows/release.yml`), so commit messages follow Conventional
Commits: `fix:` for fixes, `feat:` for new workflows or inputs, and `feat!:`
for anything that could start failing repos that pass today. Merging the
release PR it keeps open tags and publishes the version.

The repo has immutable releases turned on, so GitHub locks a released tag
against being moved or deleted. A tag pushed without a release isn't locked,
so always release rather than pushing tags by hand.

`v1` is an older floating tag, frozen at `v1.0.0`. Repos still on it keep
working; move them to an exact version when they're next touched.
