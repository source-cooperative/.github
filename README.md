# .github

Org-wide defaults and [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
for Source Cooperative.

## Claude PR Review

[`claude-pr-review.yml`](.github/workflows/claude-pr-review.yml) has Claude
review every pull request for correctness and security issues, plus an
over-engineering pass via the [ponytail](https://github.com/DietrichGebert/ponytail)
review skill. Findings land in one sticky PR comment that updates in place on
every push.

Add it to a repo by picking the "Claude PR Review" starter workflow under
**Actions → New workflow**, or by copying this in:

```yaml
# .github/workflows/claude-review.yml
name: Claude Auto Review

on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths-ignore:
      - '.github/workflows/**'

jobs:
  review:
    uses: source-cooperative/.github/.github/workflows/claude-pr-review.yml@main
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

That is the whole caller. Three things have to stay in it and cannot move into
the shared workflow:

- **`on:`** — GitHub requires the trigger to live in the calling repo. The
  `paths-ignore` guard matters: the action can't validate or run against
  modified workflow files and fails with "401 Unauthorized - Workflow
  validation failed".
- **`permissions:`** — a called workflow can only maintain or reduce the
  caller's token permissions, never elevate them. Granting them only in the
  shared workflow would be a no-op wherever the repo's default token is
  read-only.
- **`secrets:`** — mapped explicitly rather than `secrets: inherit`, so the
  review job receives only this token instead of every secret the repo holds.

### Inputs

All optional, passed under `with:`:

- `ponytail` (default `true`) — set `false` to drop the over-engineering pass.
- `plugins` / `plugin_marketplaces` — install your own Claude Code plugins
  (newline-separated `name@marketplace` and marketplace `.git` URLs).
  Caller-supplied marketplaces install unpinned from their default branch; only
  the built-in ponytail install is pinned to an exact commit.
- `extra_instructions` — text appended to the review prompt, e.g. to direct
  Claude to use a custom plugin's skill.
- `show_cost` (default `true`) — appends the estimated review cost
  (API-equivalent), duration, and turn count to the review comment.
- `model` — model ID for the review (e.g. `claude-opus-4-8`). Empty uses Claude
  Code's default. With subscription auth, bigger models consume the plan's
  usage quota faster.

### Creating the `CLAUDE_CODE_OAUTH_TOKEN` secret

1. On a machine with [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
   installed and logged in with a Claude subscription, run `claude setup-token`.
2. Approve the OAuth flow and copy the long-lived token (starts with
   `sk-ant-oat01-`).
3. Save it as an Actions secret named `CLAUDE_CODE_OAUTH_TOKEN` — at the org
   level (Settings → Secrets and variables → Actions → New organization secret)
   so every repo can map it, or per-repo. The token bills the subscription of
   whoever ran `setup-token`, so prefer a service/bot account for the org
   secret.

### Pinning

The snippet tracks `@main` so fixes propagate without touching every caller.
Pin a tag or commit SHA instead if a repo needs the review to be reproducible.

### Upstream

Adapted from [`developmentseed/.github`](https://github.com/developmentseed/.github),
which runs the same workflow. Keep the diff against upstream small so
improvements there stay cheap to pull in.

## Cloudflare Preview

[`cloudflare-preview.yml`](.github/workflows/cloudflare-preview.yml) builds a
static site and publishes it as a new *version* of one long-lived Worker per
repo, reachable at a stable per-PR alias URL, and comments the link on the pull
request.

Add it by picking the "Cloudflare Preview" starter workflow under **Actions →
New workflow**, or by copying this in:

```yaml
# .github/workflows/cloudflare-preview.yml
name: Cloudflare Preview

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  preview:
    uses: source-cooperative/.github/.github/workflows/cloudflare-preview.yml@main
    permissions:
      contents: read
      pull-requests: write
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

That is the whole caller, and it is **identical for every repo** — there are no
`with:` inputs. Package manager (pnpm vs npm), build command, and output
directory (`dist` vs `build`) are all detected. Only `on:`, `permissions:`, and
`secrets:` have to live in the caller, for the reasons given above.

### One Worker per repo, not one per PR

Each repo gets a single long-lived Worker named after it. Every PR publishes a
new *version* of that Worker with a preview alias, so:

- the dashboard groups all of a repo's previews under one entry, with history
  in its **Deployments** tab, rather than scattering them across a flat list;
- the PR link is stable — `pr-<n>-<repo>.<subdomain>.workers.dev` — and updates
  in place as commits land;
- the free plan's 100-Workers-per-account cap stops being reachable.

### Previews are not torn down

Preview aliases can only be created during a version upload, and Cloudflare
exposes no way to delete one. Only the 1000 most recently deployed aliases per
Worker are retained, oldest evicted first. **A preview therefore stays publicly
reachable after its PR closes.**

That is the deliberate cost of the grouping above. If previews must not be
publicly readable, put [Cloudflare Access](https://developers.cloudflare.com/workers/configuration/cloudflare-access/)
in front of Preview URLs at the account level — gating access is the control
that actually exists, and it is stronger than deletion anyway.

### Inputs

Both optional, and rarely needed:

- `node_version` (default `22`).
- `compatibility_date` (default `2026-08-01`) — Workers runtime compatibility
  date for the preview Worker.

### Base paths

Previews serve from the root of a `workers.dev` hostname, not a repo subpath.
A site built for GitHub Pages with a hardcoded `base` of `/<repo>/` deploys
fine and then loads nothing — every asset 404s, which reads as a broken preview
rather than a config error.

The workflow **fails the build before deploying** if the built `index.html`
references root-relative assets that do not exist in the output directory, and
names the offending path. To fix a repo: default the base to `/` and set the
subpath only in the GitHub Pages workflow, the way `zarr-viewer` and
`cog-viewer` do with `BASE_PATH`.

### Cloudflare setup

**None per repo.** The first run creates the Worker; there is nothing to
pre-create in the dashboard.

Account-level, once:

1. A registered `workers.dev` subdomain.
2. `CLOUDFLARE_API_TOKEN` with **Workers Scripts: Edit**.
3. `CLOUDFLARE_ACCOUNT_ID`.

### Blast radius

**Use a Cloudflare account dedicated to previews — not the account that runs
production.** Cloudflare API token permissions are account-level:
`Workers Scripts: Edit` applies to every Worker in the account, there is no
per-script scoping, and Edit includes delete. A preview token in the production
account could delete `source-data-proxy`.

A separate account is free and is the only hard boundary available. It also
avoids two quieter failure modes: the account-wide 100-Worker cap being consumed
by previews and blocking a production deploy, and `data.source.coop`'s own
`*-pr-<n>` preview Workers being indistinguishable from ours by name.

Beyond that: scope the org secrets to selected repositories rather than all, and
never put the credentials in a workflow- or job-level `env:` block — that
exposes them to `install` and `build`, where any postinstall script or
transitive dependency can read them. This workflow sets them on the wrangler
step alone.

GitHub does not pass secrets to `pull_request` runs from forks, so an outside
contributor's PR cannot read them. The exposure is to anyone with write access
to a repo that can see the secret, and to that repo's dependency tree.
