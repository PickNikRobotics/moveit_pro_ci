# MoveIt Pro Reusable CI Jobs
This repo showcases an example of integrating end-to-end CI jobs for MoveIt Pro applications, including workspace objective validation and intergration tests with the MoveIt Pro Runtime.

## Usage
In your main workflow file, to test all packages in your workspace **sequentially** in a container, you can use the following job definition:
```yaml
jobs:
  integration-test-in-studio-container:
    uses: PickNikRobotics/moveit_pro_ci/.github/workflows/workspace_integration_test.yaml@<version-chosen>
    with:
      image_tag: ${{ github.event_name == 'pull_request' && github.event.pull_request.base.ref || github.ref_name }}
      colcon_test_args: "--executor sequential"
    secrets: inherit
```
To test packages in your workspace **in parallel** in a container, you can utilize a matrix with the `config_package` input like in the following job definition:
```yaml
jobs:
  integration-test-in-studio-container:
    uses: PickNikRobotics/moveit_pro_ci/.github/workflows/workspace_integration_test.yaml@<version-chosen>
    strategy:
      fail-fast: false
      matrix:
        config_package: [lab_sim, hangar_sim, grinding_sim, factory_sim, space_satellite_sim, mock_sim]
    with:
      image_tag: ${{ github.event_name == 'pull_request' && github.event.pull_request.base.ref || github.ref_name }}
      colcon_test_args: "--executor sequential"
      config_package: ${{ matrix.config_package }}
    secrets: inherit
  ```

All input args:
- `image_tag`: The tag of the MoveIt Pro container image to use for the job. This can be set to the branch name or a specific tag version (example: 8.1.0). The ROS distro is automatically appended to this tag (see [Supported ROS Distributions](#supported-ros-distributions) below), so the image actually pulled is `picknikciuser/moveit-studio:<image_tag>-<ros_distro>`.
  - Note: we recommend creating branch names that match the MoveIt Pro container image tags, such as `8.1.0`, `8.2.0`, etc for your versioned out production robot applications.
- `config_package`: The name of the MoveIt Pro config package to test. This is only required when using a matrix to run tests in parallel. Default: `""` (build/test all packages).
- `colcon_build_args`: Additional colcon arguments to pass to the `colcon build` command. Default: `""`.
- `colcon_test_args`: Additional colcon arguments to pass to the `colcon test` command. Default: `""`.
- `runner`: A runner to be passed and run the integration tests. Default: `studio_16_core_runner`.
- `use_ccache`: If `true`, use ccache to speed up the colcon build. The ccache directory is restored from and saved to the GitHub Actions cache (keyed by image tag, ROS distro, and config package), and `CMAKE_{C,CXX}_COMPILER_LAUNCHER` is set to `ccache` for the build step. Default: `false`.
- `use_github_app_checkout`: If `true`, generate a GitHub App installation token for recursive checkout of private submodules. Requires the `checkout_app_id` and `checkout_app_private_key` secrets. Default: `false`.
- `github_app_checkout_repositories`: Comma or newline-separated repository names under `github.repository_owner` to include in the installation token, such as `hdt_ads_ws,ads-common`; do not use `owner/repository` names. Callers should list the calling repository and every private recursive submodule. Private submodules owned by another organization cannot be selected by this token. Leave empty to use every repository available to the App installation. Default: `""`.
- `enable_gpu`: If `true`, pass `--gpus all` to the studio container so workloads inside it can access NVIDIA hardware (CUDA inference, GPU-accelerated simulation, etc.). The caller is responsible for routing the job to a GPU-equipped runner; setting `enable_gpu: true` on a runner with no GPU exposed will fail at container start with `could not select device driver "" with capabilities: [[gpu]]`. Default: `false`.
- `image_ref`: Full container image reference template that overrides the default Docker Hub `picknikciuser/moveit-studio:<image_tag>-<ros_distro>`. Used by sister repos that need to pull a PR-built private GHCR image via `repository_dispatch`. Uses Python-style `format()` semantics: `{0}` is substituted with the matrix ROS distro at job start, so one input covers every distro the matrix expands over. Example: `ghcr.io/picknikrobotics/moveit-studio:my-branch-{0}-amd64`. Default: `""` (use Docker Hub via `image_tag`).
- `git_ref`: Git git_ref (branch, tag, or SHA) for the caller's repository to check out. Defaults to empty, which lets `actions/checkout` use the triggering ref (correct for `pull_request` and `push`). Set this when triggered by `repository_dispatch` and the caller needs to run against a specific paired branch carried in the dispatch payload (e.g., `v9.3`). Default: `""`.
- `fetch_lfs`: If `true` (default), Git LFS objects are fetched during checkout. Set `false` to skip LFS entirely for workspaces that do not use it. Ignored when `lfs_cache_s3_bucket` is set (the cache path always fetches LFS). Default: `true`.
- `lfs_cache_s3_bucket`: If set, Git LFS objects are fetched through an S3-backed cache instead of a direct pull: objects are restored from this bucket, any still-missing objects (including submodule LFS) are pulled from the Git remote, and the resulting set is saved back for future runs (keyed by the repository's full LFS object set, submodules included). Leave empty for a normal direct LFS pull. Requires the `lfs_cache_role_arn` secret, and the calling job must grant `id-token: write` permission. Default: `""`.
- `lfs_cache_aws_region`: AWS region of `lfs_cache_s3_bucket`. Default: `"us-east-1"`.

Required secrets:
- `moveit_license_key`: The MoveIt Pro license key. Passing `secrets: inherit` (as in the examples above) is the easiest way to forward it from the calling workflow.
- `checkout_app_id` and `checkout_app_private_key` (optional): GitHub App credentials used when `use_github_app_checkout` is true. The App must have at least `Contents: read` permission and be installed on the calling repository and every private submodule repository it must read. The generated installation token requests read-only repository contents even if the App permits writes.
- `lfs_cache_role_arn` (optional): AWS IAM role ARN to assume via GitHub OIDC for read/write access to `lfs_cache_s3_bucket`. Only needed when `lfs_cache_s3_bucket` is set; passed as a secret so the ARN does not appear in run logs.

## Supported ROS Distributions

The reusable workflow runs each job once per supported ROS distro via a matrix. Currently supported:

- **Humble** (`humble`)
- **Jazzy** (`jazzy`)

For each distro, the workflow pulls `picknikciuser/moveit-studio:<image_tag>-<ros_distro>`. MoveIt Pro began supporting ROS Jazzy in 9.2.0. Jobs for each distro run in parallel and are reported as separate matrix entries in the GitHub Actions UI.

## Backport Workflow

`backport.yaml` opens backport PRs for merged pull requests with [korthout/backport-action](https://github.com/korthout/backport-action). It runs for a merged PR that has a `backport <branch>` label, or when someone comments `/backport <branch>` on a merged PR. Each generated PR copies the source PR's `Release notes` section and gets the `backport` label. Auto-merge is enabled on it.

The calling repository owns the triggers. A reusable workflow cannot declare them itself:
```yaml
name: Backport merged pull request

on:
  pull_request:
    types: [closed]
  issue_comment:
    types: [created]

permissions:
  contents: read

jobs:
  backport:
    uses: PickNikRobotics/moveit_pro_ci/.github/workflows/backport.yaml@<commit-sha>
    secrets:
      backport_app_client_id: ${{ secrets.BACKPORT_APP_CLIENT_ID }}
      backport_app_private_key: ${{ secrets.BACKPORT_APP_PRIVATE_KEY }}
```

GitHub blocks `pull_request_target` in public repositories unless an Actions event policy allows it, so the example uses `pull_request`. A private repository may keep `pull_request_target`; the workflow accepts both. A `pull_request` run gets no secrets for a PR from a fork, or when Dependabot triggered it, so the label path skips those runs without a notice. Backport such a PR with a `/backport <branch>` comment.

Inputs:
- `description_preamble`: Markdown placed in the generated PR body between the `Backport of #N` line and the copied Release notes section. Use it for sections your PR-description check requires. Default: `""`.

Required secrets:
- `backport_app_client_id` and `backport_app_private_key`: credentials of the GitHub App that opens the PRs. A PR opened with the default `GITHUB_TOKEN` does not trigger other workflows, so its required checks would never report. Install the App on the calling repository with these repository permissions:
  - Contents: write, to push the backport branch.
  - Pull requests: write, to open the PR and enable auto-merge.
  - Issues: write, to add labels and assignees and to post result comments.
  - Workflows: write. Without it, a backport that touches `.github/workflows/` fails to push.
  - Metadata: read (granted to every App). The `/backport` comment path uses it to check that the commenter has write access.

Only a commenter with write access can trigger a backport with `/backport <branch>`. A comment-triggered run backports to that one branch and ignores any `backport <branch>` labels already on the PR.

Merge commits on the source PR are skipped, so a PR whose branch was updated by merging its base still backports. Only the non-merge commits are cherry-picked. A conflict fix made inside a skipped merge is not carried over, and commits merged in from a branch other than the base are still picked.

## Reusable Actions

### `find_release_branch`
Composite action that lists the calling repository's branches and outputs the highest `v<major>.<minor>` branch name (e.g. `v9.5`). Used by the `batch-merge-release-branch` workflows across MoveIt Pro repos to pick the active release branch to merge into `main`.
```yaml
- name: Get current release branch
  id: get_current_release_branch
  uses: PickNikRobotics/moveit_pro_ci/.github/actions/find_release_branch@<commit-sha>
- name: Use it
  run: echo "Release branch is ${{ steps.get_current_release_branch.outputs.branch }}"
```
Pin by commit SHA for reproducibility.
