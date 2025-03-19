Welcome to the meegsim wiki! Currently, it only contains some notes about development.

## Releasing a new version

This could be potentially be done with GitHub Actions, but here's a checklist for now:

1. Update the version number in `pyproject.toml`.
2. Change the `Unreleased` entry in the `CHANGELOG.md` to the respective version.
3. Copy the changelog for the new version to `docs/changelog/*version*.md` and include it in the `docs/development/whats_new.rst`.
4. Upload the package to PyPI.

