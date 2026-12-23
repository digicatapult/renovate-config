# Renovate Config

## Usage

### Organisation setup
Get a github orgnisation administrator to:
- Ensure renovatebot is added with [access to the repository](https://github.com/apps/renovate) in the org.

- Ensure renovate approver is added with [access to the repository](https://github.com/apps/renovate-approve) in the org.

### Repository Setup

Ensure that the repository has the following branch protection settings:

- [x] Require a pull request before merging
	- [x] Require Approvals (1)
	- [x] Dismiss stale pull request approvals when new commits are pushed
	- [ ] Require review from Code Owners
	- [ ] Restrict who can dismiss pull request reviews
	- [x] Allow specified actors to bypass required pull requests Specify
		- [Renovate](https://github.com/apps/renovate/installations/32996850).
	- [x] Require approval of the most recent reviewable push
- [x] Require status checks to pass before merging (If you have status checks)
	- [x] Require branches to be up to date before merging
	- Run lint
	- Run tests
	- Check Version
	- Run dependency check
	- Build docker image
- [x] Require conversation resolution before merging

### Codebase

Add this into your application repositories `renovate.json`:

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>digicatapult/renovate-config"]
}
```

Docker image behaviour (Dockerfiles and Compose files):

- **Digests are pinned** (`docker:pinDigests`), e.g. `node:24-alpine` becomes `node:24-alpine@sha256:…`. Without a digest Renovate only looks for a newer tag at the same precision, so a floating tag like `24-alpine` never gets a PR for a patch release or a base-OS rebuild, and already-built images keep whatever was current when they were built.
- **Patch and digest updates automerge** outside office hours, grouped as `Docker - patch and digest updates`. These are how runtime and OS security fixes reach our images.
- **Major and minor updates need review**, grouped as `Docker - updates`.

Node.js major upgrades are grouped into one `Node.js major` PR per repository. The group covers Docker images with package names `node` or ending in `/node` (including registry-qualified names such as `dhi.io/node`), `actions/setup-node` `node-version`, explicit `node_version` caller arguments, `package.json` `engines.node` and `@types/node`. Custom `node_version` entries update for major releases only, once the new Node.js major becomes LTS. Calls without an explicit `node_version` use the default configured by their shared workflow. Updates to other `engines` entries are currently disabled.

Python minor and major upgrades are grouped into a `Python version` PR per update type in each repository. The group covers Docker images named `python` or ending in `/python`, `actions/setup-python` `python-version`, Poetry `python` constraints, `.python-version` files and explicit `python_version` caller arguments in workflows. Updates wait 3 days after release, except for registries without release timestamps, such as `dhi.io/python`. Poetry `python` constraints use `replace`, and two-sided constraints such as `>=3.10,<3.13` use `widen` to keep the minimum version.

Prefer an exact version as well as the digest (`node:24.22.1-alpine@sha256:…`), so the running version is visible in the Dockerfile.

#### Terraform / Terragrunt repositories

For repositories containing Terraform or Terragrunt infrastructure code (e.g. `*-tf-infra`, `*-terragrunt-infra`), use the `terraform` preset instead:

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>digicatapult/renovate-config:terraform"]
}
```

This preset enables managers for:

- `.tf` files — Terraform providers, registry modules, and `required_version` constraints
- `terragrunt.hcl` files — Terragrunt module sources
- `.terraform-version` and `.terragrunt-version` — CLI version pinning (asdf/tfenv style)
- GitHub Actions workflows (inherited from the default preset)

Behaviour:

- **No automerge** for any Terraform-related update — every change requires a human review of the resulting `terraform plan`.
- **Grouped PRs** — minor and patch updates for providers / modules are batched into a single PR per ecosystem to reduce noise; major updates get their own PR labeled `major-update`.
- **Business hours only** — PRs are opened Monday–Friday, 09:00–17:00 (Europe/London) so reviewers are available.
- **Rate limited** — at most 2 new PRs per hour and 5 concurrent open PRs.
- **3-day stability wait** for grouped minor/patch updates to avoid pulling in immediately-yanked releases.

#### Ansible repositories

For repositories containing Ansible playbooks, roles and Molecule scenarios (e.g. `*-playbooks`), use the `ansible` preset:

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>digicatapult/renovate-config:ansible"]
}
```

This preset enables managers for:

- `requirements.txt` — Python tooling (`ansible-core`, `molecule`, `molecule-plugins`)
- `requirements.yml` / `galaxy.yml` — Ansible Galaxy collections and roles
- `roles/*/tasks/*.yml` — container images referenced by `docker_container` tasks
- `molecule/*/molecule.yml` — platform images, via an annotated custom manager (see below)
- Dockerfiles, Compose files and GitHub Actions workflows

Behaviour:

- **`rangeStrategy` is `bump`** for both pip and Galaxy dependencies. Our requirements files use `>=` constraints, which are already satisfied by any newer release, so without this Renovate raises no PRs at all.
- **`ansible-core` never automerges**, on majors or minors. A minor can change module defaults underneath the playbooks and Molecule is the only thing that would catch it. The rest of the Python tooling is test-only and automerges after the stability wait.
- **Grouped PRs** — minor and patch updates are batched per ecosystem (pip tooling, Galaxy collections, Molecule images). Majors get their own PR labeled `major-update`.
- **Rate limited** — at most 2 new PRs per hour and 5 concurrent open PRs, to avoid swamping a Molecule matrix.
- **3-day stability wait** on all updates.

##### Tracking Molecule platform images

Molecule images are usually built from a `MOLECULE_DISTRO` variable, so Renovate cannot infer the package name from the image string. Annotate it with the real package name, and pin a digest:

```yaml
platforms:
  - name: instance
    # renovate: datasource=docker depName=geerlingguy/docker-ubuntu2204-ansible
    # yamllint disable-line rule:line-length
    image: "geerlingguy/docker-${MOLECULE_DISTRO:-ubuntu2204}-ansible:latest@sha256:9ac7..."
```

A digest is 71 characters on its own, so the image line will breach a 120-character `line-length` rule no matter how it is folded. The manager tolerates comment lines between the annotation and the image, so a `yamllint disable-line` can sit between them rather than the repo relaxing its lint config.

The digest is not optional. The `geerlingguy/docker-*-ansible` images publish only a `latest` tag, so there is no version to track and a bare `:latest` gives a silently changing CI baseline. Pinning the digest makes the base reproducible and lets Renovate raise digest-update PRs. The custom manager requires the `@sha256:` suffix and will not match an image without it.

#### Flux repositories

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>digicatapult/renovate-config:flux"]
}
```

#### Helm chart repositories

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>digicatapult/renovate-config:helm"]
}
```

## Adding a new preset

Presets are published and validated from the `files` array in `package.json`. `npm test` derives its argument list from that array, so a new preset only needs adding in one place — but it does need adding, or it ships unvalidated.

## Links

- [Configuration Options](https://renovatebot.com/docs/configuration-options)
- [Renovate Presets](https://docs.renovatebot.com/config-presets/)

---

Released under the [APACHE 2](LICENSE).
