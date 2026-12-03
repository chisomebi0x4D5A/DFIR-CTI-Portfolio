# GitHub Publishing Workflow

## Initial setup
1. Create a new **private** GitHub repository.
2. Install Git and confirm `git --version` works.
3. Open this folder as an Obsidian vault.
4. Install/enable Obsidian Git.
5. Initialize Git in the vault if needed, add the GitHub repository as `origin`, and authenticate.
6. Make an initial commit and push; verify the repository contents.
7. Only make the repository public after reviewing files and Git history.

## Recommended Obsidian Git settings
- Commit message: `vault: {{date}}`
- Auto commit: Off initially.
- Auto push: Off initially.
- Pull on startup: Off initially.

Use manual review → stage → commit → push until the workflow is dependable.

## Each publication
1. Review changed filenames.
2. Open changed notes and inspect content.
3. Inspect the staged diff.
4. Confirm no evidence, malware, secrets, sensitive data, or unreviewed raw outputs are staged.
5. Commit with a descriptive message, e.g. `case: document initial Stuxnet memory triage`.
6. Push and inspect the result on GitHub.

## Important
`.gitignore` does not remove files already tracked. Deleting a secret in a later commit does not
remove it from Git history. If sensitive material is pushed, stop publishing and follow GitHub's
sensitive-data removal guidance; rotate exposed credentials where applicable.
