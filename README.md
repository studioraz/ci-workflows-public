# ci-workflows-public

Reusable GitHub Actions workflows for Studio Raz public repositories.

This repository is public because a public repository cannot call workflows from a
private one. Don't add secrets, client names or internal details here.

| Workflow | Purpose | Caller template |
|---|---|---|
| [`release-please.yml`](docs/release-please.md) | SemVer release PRs, tags and GitHub Releases for standalone modules | [`callers/release-please.yml`](callers/release-please.yml) |

## Contributing

- Callers run these workflows from `master` with their own tokens, so every change goes
  through a pull request with passing CI.
- Pin third-party actions to a full commit SHA, with the version in a comment.
- Put scripts in a composite action under `actions/<name>/`, with tests in `tests/<name>/`.
