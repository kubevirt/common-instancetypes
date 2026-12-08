# AGENTS.md

Instructions for AI coding agents working in this repository.

## Overview & scope

This repo ships [KubeVirt](https://kubevirt.io) [VirtualMachineInstancetype](https://kubevirt.io/user-guide/virtual_machines/instancetypes/) and [VirtualMachinePreference](https://kubevirt.io/user-guide/virtual_machines/instancetypes/) manifests as kustomize-built YAML. Human-facing docs: [README.md](./README.md), [DEVELOPMENT.md](./DEVELOPMENT.md), [docs/labels.md](./docs/labels.md).

This file applies to the whole repo. If nested `AGENTS.md` files are added later, the closest file to the edited path wins; explicit user instructions override both.

| Path                                                          | Purpose                                                                           |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `instancetypes/`                                              | Series definitions (u, o, cx, m, n, rt, d) and sizes                              |
| `preferences/`                                                | Guest OS / workload preferences (Linux, Windows, RHEL, etc.)                      |
| `preferences/components/`                                     | Reusable preference fragments (EFI, disk bus, …)                                  |
| `VirtualMachine*Instancetypes` / `VirtualMachine*Preferences` | Top-level kustomize entrypoints for partial installs                              |
| `scripts/`                                                    | Generate, lint, validate, cluster helpers                                         |
| `tests/`                                                      | Go unit tests (`unittests/`) and cluster functests (`functests/`)                 |
| `tools/`                                                      | Vendored Go modules used to install `kustomize`, `yq`, `kubeconform` into `_bin/` |
| `_build/`                                                     | **Generated** bundles (do not edit by hand)                                       |
| `_bin/`                                                       | **Generated** local tool binaries                                                 |

## Build, test & validation commands

Run from the repository root unless noted. Prefer `make` targets over inventing commands.

```bash
# Default CI-style check (lint, validate, readme, test-lint, unit tests)
make

# Regenerate bundles under ./_build after changing source YAML/kustomize
make generate

# Validate generated manifests against KubeVirt OpenAPI schema
make validate

# Refresh README resource tables (required when adding/removing resources)
make readme

# Fail if generated output or README is out of date
make check-tree-clean

# Scoped checks
make lint          # yamllint, shellcheck (via scripts/cri.sh)
make test          # cd tests && go test ./unittests/...
make test-lint     # golangci-lint + go vet on tests/
make test-fmt      # gofumpt on tests/
```

Containerized toolchain (optional):

```bash
COMMON_INSTANCETYPES_CRI=podman make build_image
COMMON_INSTANCETYPES_CRI=podman make
```

Cluster functests (need a running cluster; slow):

```bash
make cluster-up && make cluster-sync && make cluster-functest
# or against KubeVirt main: make kubevirt-up && make kubevirt-sync && make kubevirt-functest
```

Install vendored CLI tools into `./_bin` (added to `PATH` by the Makefile):

```bash
make kustomize yq kubeconform golangci-lint
```

## Conventions & patterns

### Instance type naming

Follow the schema in [README.md](./README.md): `{class}{version}.{size}` (e.g. `u1.xlarge`, `cx1.medium1gi`). Classes: `u`, `o`, `cx`, `m`, `n`, `rt`, `d` (see series table in README).

### Source layout

- Series live under `instancetypes/<class>/<version>/` (e.g. `instancetypes/u/1/`).
- Sizes are often in `sizes.yaml` or series-specific YAML; kustomize wires them together.
- Preferences mirror OS/vendor paths under `preferences/` (e.g. `preferences/rhel/9/amd64/`).
- Shared preference building blocks go in `preferences/components/`.

### Labels

When adding or changing instance types, set labels documented in [docs/labels.md](./docs/labels.md) (`instancetype.kubevirt.io/cpu`, `memory`, `size`, class-specific optional labels, etc.). Version labels on bundles are injected at generate time—do not duplicate that logic in hand-written source.

### API version

Resources use `apiVersion: instancetype.kubevirt.io/v1beta1` unless the repo has already migrated; match neighboring files in the same directory.

### Go tests

- Edit tests under `tests/unittests/` or `tests/functests/`.
- Do **not** edit `tests/vendor/` or `tools/vendor/`.
- Match existing Ginkgo/Gomega style in functests.
- Use `DescribeTable` or `Entry` for parameterized tests whenever possible; avoid duplicating test logic across individual `It` blocks.

### Scripts

Shell scripts live in `scripts/` and are invoked by the Makefile. Keep them executable; `shellcheck` runs in `make lint`.

## Adding a preference

Playbook for agents (and humans). When the user gives minimal input (e.g. “add preference `foo` like `debian`”), copy the named template, apply their deltas, then run validation below.

### Minimum input from the user

Ask only if not inferable from “like `debian`” / “like `windows.2k25`” or sibling preferences:

| Field             | Example                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| **Name**          | `debian`, `windows.2k25.virtio`, `rhel.9.arm64`                           |
| **Template**      | “like debian”, “like windows 2k25 virtio”, “like rhel.9 amd64”            |
| **Requirements**  | CPU/memory (or “same as rhel.9”)                                          |
| **Boot functest** | yes/no; container image; SSH user (Linux) or Windows checks               |
| **Architectures** | `amd64`, `arm64`, `s390x` (multi-arch → separate dirs or arch components) |

Add a boot functest only if the user requests one **and** its image reference is known to be pullable where it will run; CI lane selection is a separate check (see [Boot functests](#boot-functests-optional-manual-wiring)).

### Copy-from templates

| Kind                 | Copy from                                                  | Resulting preference name                             |
| -------------------- | ---------------------------------------------------------- | ----------------------------------------------------- |
| Generic Linux (EFI)  | `preferences/debian/`                                      | `metadata.name` patch → e.g. `debian`                 |
| Linux (no EFI)       | `preferences/linux/` subtree                               | e.g. `linux`, `legacy`                                |
| Virtio transitional  | `preferences/linux-virtio-transitional/`                   | `linux.virtiotransitional`                            |
| Multi-arch Linux     | `preferences/fedora/` or `preferences/rhel/9/`             | per-arch dirs + `preferences/<os>/kustomization.yaml` |
| Windows (base)       | `preferences/windows/2k25/`                                | `windows.2k25` via `nameSuffix` on `../base`          |
| Windows (virtio)     | `preferences/windows/2k25_virtio/`                         | `windows.2k25.virtio`                                 |
| Windows variant only | `preferences/windows/11_virtio_dedicated/`                 | extends sibling; often **no** new functest            |
| DPDK / realtime      | `preferences/rhel/9_dpdk/`, `preferences/rhel/9_realtime/` | extra requirement labels + components                 |

### Files to create or update

**Every new preference family** (typical Linux single-name layout):

```
preferences/<dir>/
  kustomization.yaml          # resources + components + name patches
  metadata/kustomization.yaml # Component patches (often identical to debian)
  metadata/metadata.yaml      # display-name, tags, iconClass
  requirements/kustomization.yaml
  requirements/requirements.yaml  # spec.requirements + required-cpu/memory labels
```

Also add `- ./<dir>` to the parent `resources:` list:

- Top-level OS: `preferences/kustomization.yaml`
- Windows only: `preferences/windows/kustomization.yaml`

**Boilerplate that rarely changes:** `metadata/kustomization.yaml` and `requirements/kustomization.yaml` match `preferences/debian/`; only `metadata.yaml` and `requirements.yaml` are OS-specific.

**New shared behavior** (unusual NIC, disk bus, PCI hole): add under `preferences/components/`, reference from the preference `kustomization.yaml` `components:` list (see `preferences/windows/xp/` → `pcihole64`).

**Requirements labels** must match `spec.requirements` (unit tests enforce this). See [docs/labels.md](./docs/labels.md) for `instancetype.kubevirt.io/required-cpu` and `required-memory`.

### Kustomize patterns (quick reference)

**Linux (single name, EFI):** base `../linux-efi`, patch `/metadata/name` to the final preference name on both `VirtualMachinePreference` and `VirtualMachineClusterPreference`.

**Windows:** base `../base` (under `preferences/windows/<version>/`), `nameSuffix: ".<version>"` produces `windows.<version>`. Virtio dir: `resources: [../<version>]`, virtio components, `nameSuffix: .virtio`.

**Multi-arch:** shared `requirements/` at family root; per-arch subdirs add `preferred-architecture` / `required-architecture` components and their own `metadata/` (see `preferences/fedora/amd64/`).

### What is already automatic (do not do by hand)

| Task                                          | How                                                                                                                                                              |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| README preference table                       | `make readme` only — never edit the table in README.md manually                                                                                                  |
| Unit tests for labels/requirements            | `tests/unittests/` loads `_build/common-clusterpreferences-bundle.yaml`                                                                                          |
| “All preferences with requirements” functests | Dynamic list in `tests/functests/instancetype_test.go`; add to `skipPreference` only for exceptions (`legacy`, `linux`, `linux.efi`, `linux.virtiotransitional`) |

### Boot functests (optional, manual wiring)

Add one only when the user requests it **and** its image reference is known to be pullable where the test will run. CI lane selection is a separate check; a missing lane alone does not block a requested public-image entry.

**Image availability** (a `registry:5000/...` default alone proves nothing about who can pull the image):

- **Public:** `quay.io/containerdisks/<distro>:<tag>` (e.g. Fedora, Ubuntu, Debian), pulled directly.
- **Mirrored by this repo:** `registry:5000/<name>:<tag>` for Oracle Linux and Validation OS only; `make cluster-sync-containerdisks` / `make kubevirt-sync-containerdisks` copy the `ORACLE_LINUX_IMAGE` and `VALIDATION_OS_IMAGE` sources from the `Makefile` into the cluster registry. A new mirrored image also needs `tests/image/`, `Makefile` and `scripts/kubevirt*.sh` changes.
- **CI-only or private** (anything else), before adding the `Entry`:
  - identify the exact CI job and the image reference or `--<guest>-container-disk` override it provides;
  - confirm from that job's definition that it can pull the image and that its focus regex selects the `Entry`;
  - if that is unknown, ask the user and never claim coverage. Do not invent references, point defaults at private registries or add credentials.

**Wiring** (follow the nearest existing guest):

1. `tests/functests/test_suite_test.go`: a `default<Guest>ContainerDisk` constant (default reference), a `<guest>ContainerDisk` package variable and a `flag.StringVar` in `init()` registering `--<guest>-container-disk`.
2. `tests/functests/instancetype_test.go`: one `Entry(...)` in `DescribeTable("a Linux guest with", ...)` or `"a Windows guest with"`. Pass the package variable, not the constant, so `FUNCTEST_EXTRA_ARGS='--<guest>-container-disk=<image>'` can override it.

`Entry(description, image variable, instance type, map[arch]preference, []testFn)`: map only architectures the image supports to existing preference names (other architectures are skipped), and reuse the closest entry's description spelling, instance type and checks (`expectGuestAgentToBeConnected`, `expectSSHToRunCommandOnLinux("<cloud-init user>")`).

**CI lanes** are presubmits in [`kubevirt/project-infra`](https://github.com/kubevirt/project-infra/blob/main/github/ci/prow-deploy/files/jobs/kubevirt/common-instancetypes/common-instancetypes-presubmits.yaml):

- Each boot lane sets a case-sensitive `--ginkgo.focus="VirtualMachine using a preference is able to boot a Linux guest with .*<Name>"` (`a Windows guest with` for Windows); many pin one version.
- If no lane selects the new entry, ask whether a change in `kubevirt/project-infra` is in scope.

**Validation:**

- `FUNCTEST_EXTRA_ARGS='--ginkgo.dry-run --ginkgo.focus="<regex>"' make functest` lists the specs a regex selects without a cluster; its `Passed`/`SUCCESS!` output is not a guest boot.
- Report boot/SSH coverage only when the new spec itself passes (not skipped) in a focused `make cluster-functest` run or in the CI lane that selects it.

Upstream sometimes splits preference and functest into two commits; either order is fine if `make` passes.

### Agent workflow (end-to-end)

1. Identify template from user message or closest existing preference.
2. Create/update kustomize tree and parent `kustomization.yaml` `resources:`.
3. Run from repo root:

```bash
make generate validate test readme
make test-lint   # if Go tests changed
```

4. If boot functests were added and a cluster is available: `make cluster-sync`, then a focused `make cluster-functest` (see [Boot functests](#boot-functests-optional-manual-wiring); slow; user may run this).
5. Before PR: `make check-tree-clean`.

### When not to add functests

- Variant preferences (e.g. dedicated virtio) that reuse an already-tested guest.
- No container disk image in CI yet (preference YAML only; functest follow-up later).
- User explicitly asks for preference manifests only.

## Workflow for typical changes

1. Edit YAML/kustomize under `instancetypes/` and/or `preferences/`.
2. Run `make generate validate test`.
3. If resources were added, removed, or renamed: `make readme`.
4. Before opening a PR: `make check-tree-clean`.

## Commits & Commit Messages

- Give each distinct piece of work its own small commit that stands on its own; for example, a new preference and its boot functest can be separate commits. Fold review fixes into the commit they correct instead of stacking fixup-only commits.
- Start the subject with a Conventional Commit type and optional scope, as in this repository's history: `docs:`, `feat(preference):`, `fix(hack):`, `test:`.
- When a commit resolves a GitHub issue, add `Fixes #<id>` or `Closes #<id>` to the message.
- Keep the subject brief and specific, and use the body to explain what changed and why.

## Pull requests

Use [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md): describe what/why, link issues, fill the `release-note` block (`NONE` if not needed).

## Safety & guardrails

- **Do not** commit secrets, kubeconfigs, or cluster credentials.
- **Do not** hand-edit files in `_build/`, `_bin/`, `_cluster-up/`, `_kubevirt/`, or `_schemas/`.
- **Do not** modify vendored trees (`tests/vendor/`, `tools/vendor/`) except via upstream vendor bumps.
- **Do not** run destructive cluster or git commands unless the user explicitly asks.
- **Do not** push or open PRs unless the user asks.
- Prefer minimal diffs: one series or one preference family per change when possible.
- When unsure about series characteristics (hugepages, dedicated CPU, DPDK node labels, etc.), read the series section in [README.md](./README.md) before changing specs.

## Where to look

| Task               | Start here                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Add a VM size      | `instancetypes/<series>/`, then `make readme`                                                          |
| Add OS preference  | [Adding a preference](#adding-a-preference); copy `preferences/debian/` or `preferences/windows/2k25/` |
| Add boot functest  | [Boot functests](#boot-functests-optional-manual-wiring); `tests/functests/`                           |
| Label semantics    | [docs/labels.md](./docs/labels.md)                                                                     |
| Makefile targets   | [DEVELOPMENT.md](./DEVELOPMENT.md), [Makefile](./Makefile)                                             |
| Install to cluster | `kustomize build \| kubectl apply -f -` (see DEVELOPMENT.md)                                           |
