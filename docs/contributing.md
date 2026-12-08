# Contributing

This guide covers guest boot functests and commit conventions for contributors; [AGENTS.md](../AGENTS.md) links here for agent workflows.

## Guest boot functests

Add one only when requested **and** its image reference is known to be pullable where the test will run. CI lane selection is a separate check; a missing lane alone does not block a requested public-image entry.

**Image availability** (a `registry:5000/...` default alone proves nothing about who can pull the image):

- **Public:** `quay.io/containerdisks/<distro>:<tag>` (e.g. Fedora, Ubuntu, Debian), pulled directly.
- **Private:** default to the image's cluster-visible `registry:5000/<name>:<tag>` reference, never its private source reference (e.g. `quay.io/kubevirtci/...`), and only when the target environment supplies the image at that reference; not every private image is available in every test cluster. `make cluster-sync-containerdisks` / `make kubevirt-sync-containerdisks` copy some private sources into the cluster registry: see the `Makefile` and the `sync-containerdisks` functions in `scripts/kubevirt.sh` and `scripts/kubevirtci.sh` for the current source-to-registry mappings, and extend them (plus any tag file under `tests/image/`) to sync a new image. Any other `registry:5000` image must be supplied by the environment that runs the test. Before adding the `Entry`:
  - identify the exact CI job or sync step that supplies the image at that reference, or the `--<guest>-container-disk` override the job provides;
  - confirm from that job's definition that it can pull the image and that its focus regex selects the `Entry`;
  - if that is unknown, confirm with the requester and never claim coverage. Do not invent references, use a private source reference as the default or add credentials.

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

## Commits & Commit Messages

- Give each distinct piece of work its own small commit that stands on its own; for example, a new preference and its boot functest can be separate commits. Fold review fixes into the commit they correct instead of stacking fixup-only commits.
- Start the subject with a Conventional Commit type and optional scope, as in this repository's history: `docs:`, `feat(preference):`, `fix(hack):`, `test:`.
- Do not put issue-closing keywords such as `Fixes #<id>` or `Closes #<id>` in commit messages: Prow's `invalidcommitmsg` plugin, enabled for the kubevirt organization, can then add the `do-not-merge/invalid-commit-message` label to the PR. Link issues in the PR description instead, using the issue field of [.github/PULL_REQUEST_TEMPLATE.md](../.github/PULL_REQUEST_TEMPLATE.md).
- Keep the subject brief and specific, and use the body to explain what changed and why.
