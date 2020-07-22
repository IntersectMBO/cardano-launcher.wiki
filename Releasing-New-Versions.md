A Github [post-release workflow](https://github.com/input-output-hk/cardano-launcher/actions?query=workflow%3APost-release) automates delivery of releases to the [npm.org registry](https://www.npmjs.com/package/cardano-launcher).
1. Branch from `master`, bump the version in `package.json`, and merge to master via a PR.
2. Make a release from `master`, documenting the changes since last release.
3. Assign tag to match version in `package.json`.
4. That's it! View the Actions tab to see the workflow run.