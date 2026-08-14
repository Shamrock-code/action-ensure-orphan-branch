# Ensure Orphan Branch

GitHub composite action that creates a named orphan branch if it is missing. If the branch already exists, the action does nothing.

## Usage

```yaml
name: Ensure Orphan Branch

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  ensure-orphan-branch:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: Shamrock-code/action-ensure-orphan-branch@v1
        with:
          branch_name: orphan-branch
```

## Inputs

| Name | Required | Description |
|------|----------|-------------|
| `branch_name` | No | Branch to create when missing. Defaults to `orphan-branch`. |

## Requirements

- The calling job must check out the repository first so `origin` is available.
- Creating the branch runs `git checkout --orphan` and `git rm -rf .` in that workspace.
- The new branch starts with a `README.md` that records the branch name: `Orphan branch name : $BRANCH_NAME`.
- The job needs `contents: write` permission to push the branch when it is created.

## License

MIT — see [LICENSE](LICENSE).
