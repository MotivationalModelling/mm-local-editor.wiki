## Current release process

The repository uses `develop` and `main` as the main branches. Releases are versioned and tagged automatically from `main`.

1. Create a pull request into `develop`.
2. Run the checks in [Testing](Testing) and make sure the pull request is reviewed and approved.
3. Merge the pull request into `develop`.
4. When you are ready to make a release, merge `develop` into `main`.
5. Check that `main` workflows have succeeded:
   - `Deploy` publishes the build to GitHub Pages.
   - `Release Version` calculates the next `YYYY.N` version, updates `pacakage.json`, commits it, and creates the matching Git tag.

Do not attempt to manually edit the version or tag unless the release workflow has failed.

## Release checklist
- [ ] All changes marked for this release are merged into `develop`.
- [ ] All unit/component tests pass.
- [ ] Lint passes.
- [ ] The production build succeeds.
- [ ] Cypress tests pass.
- [ ] `main` deployment succeeds.
- [ ] The new version tag and deployed site work as intended.