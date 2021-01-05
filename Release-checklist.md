## Preparing the release

- [ ] Update [Changelog](https://github.com/input-output-hk/cardano-addresses/blob/master/ChangeLog.md) with all relevant information for upcoming release. 

- [ ] Bump version in:
 - https://github.com/input-output-hk/cardano-addresses/blob/master/command-line/package.yaml
 - https://github.com/input-output-hk/cardano-addresses/blob/master/core/package.yaml

- [ ] Once changelog and version updates are merged, add new tag (same as newly bumped version) and push it, e.g.:

  ```sh
  $ git checkout master
  $ git pull
  $ git tag -s 3.1.1
  $ git push origin --tags
  ```

- [ ] Make sure all [CI workflows](https://github.com/input-output-hk/cardano-addresses/actions) pass for pushed tag.

- [ ] Create release notes based on [Changelog](https://github.com/input-output-hk/cardano-addresses/blob/master/ChangeLog.md). Manually attach binaries to the release for:
 - [Windows](https://github.com/input-output-hk/cardano-addresses/actions?query=workflow%3A%22Continuous+Integration+%28Windows%29%22)
 - [Linux](https://github.com/input-output-hk/cardano-addresses/actions?query=workflow%3A%22Continuous+Integration+%28Linux%29%22)


- [ ] Smoke test Windows and Linux binaries on respective operating systems.

## Publication

- [ ] Once everyone has signed off (i.e. Tech lead, QA & Release manager), publish the release draft.
- [ ] Make sure that [Changelog](https://github.com/input-output-hk/cardano-addresses/blob/master/ChangeLog.md) includes date for the latest release.
