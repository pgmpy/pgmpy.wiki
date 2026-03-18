pgmpy has a bunch of GitHub Actions workflows for continuous integration. Following is a short desciption of what each of them do:

## Test Suite (`ci.yml`)

Runs on every pull request, push to `dev`, and merge group.

### Jobs

**test-nosoftdeps** — Tests with core dependencies only.
- Matrix: Python 3.10, 3.14
- Split across 3 parallel shards using `pytest-split`

**test-fulldep** — Tests with all optional dependencies installed.
- Matrix: Python 3.10, 3.14
- Split across 3 parallel shards using `pytest-split`
- Each shard collects coverage data and uploads it as an artifact

**merge-coverage** — Runs after `test-fulldep` completes.
- Downloads coverage artifacts from all 3 shards
- Combines them with `coverage combine` and uploads to Codecov

### Test splitting

Tests are split using [pytest-split](https://github.com/jerry-git/pytest-split) with the `duration_based_chunks` algorithm. This keeps test classes together in a single shard (important for shared `setUpClass` fixtures) while balancing total duration across shards.

Split configuration:
- **Number of shards**: Controlled by `matrix.group: [1, 2, 3]` and `--splits 3` in the pytest command. To change the split count, update both.
- **Duration data**: Stored in `.test_durations` at the repo root. This JSON file maps test IDs to their durations in seconds and is used by `pytest-split` to balance shards.

## Test Suite Full (`ci-nightly.yml`)

Runs daily at 06:00 UTC and can be triggered manually via `workflow_dispatch`.

### Jobs

**test-nosoftdeps** — Tests with core dependencies only.
- Matrix: Python 3.10–3.14, across Ubuntu/Windows/macOS (15 combinations)
- `fail-fast: false` so all combinations run even if one fails

**test-fulldep** — Tests with all optional dependencies.
- Same 15-combination matrix
- Runs with `--store-durations` to record actual test durations
- The `ubuntu-latest` + `Python 3.14` run uploads the `.test_durations` artifact

**update-test-durations** — Keeps `.test_durations` in sync with the test suite.
- Downloads the durations artifact from `test-fulldep`
- Compares test names (keys) against the committed `.test_durations`
- If tests were added or removed, opens a PR to `dev` with the updated file
- Duration value changes alone do not trigger a PR

**notify** — Opens or comments on a GitHub issue labeled `nightly-ci-failure` if any test job fails.

## Linting Checks (`lint.yml`)

Runs on pull requests and merge groups.

### Jobs

**lint** — Runs pre-commit hooks on changed files only.
- Uses Python 3.12
- Detects changed files by diffing the PR base and head SHAs
- Runs `pre-commit run` against those files

## Doctests (`doctests.yml`)

Runs on every pull request, push to `dev`, and merge group.

### Jobs

**doctest** — Runs doctests for modules listed in `doctest_modules.txt`.
- Matrix: Python 3.10, 3.14
- Skips if `doctest_modules.txt` is empty or all lines are commented out

## Notebook Tests (`notebooks.yml`)

Runs on every pull request, push to `dev`, and merge group.

### Jobs

**notebook-tests** — Executes Jupyter notebooks listed in `notebook_test_list.txt` using `nbmake`.
- Matrix: Python 3.10, 3.14
- Installs all optional dependencies (`.[all,tests,optional]`)
- Skips if `notebook_test_list.txt` is empty or all lines are commented out

## CodeQL Analysis (`codeql.yml`)

Runs on pushes and PRs to `dev`/`main`, plus weekly on Sundays at 00:00 UTC.

### Jobs

**codeql** — Runs GitHub's CodeQL static analysis for Python to detect security vulnerabilities and code quality issues.

## Stale Issues & PRs (`stale.yml`)

Runs daily at 00:30 UTC. Only active on the `pgmpy` organization.

### Behavior

- **PRs**: Marked stale after 5 days of inactivity
- **Issues**: Marked stale after 30 days of inactivity
- Stale items are labeled `status: stale` but are never auto-closed

## Secrets

| Secret | Used by |
|---|---|
| `CODECOV_TOKEN` | `codecov/codecov-action` in `ci.yml` and `ci-nightly.yml` |