## Preparing the release

- [ ] Create a new PR with bumping changes in the following files:

``` 
‎.github/workflows/haskell.yml
cardano-addresses.cabal
```

- [ ] Make sure Changelog.md is adjusted and the next version section is added:

- [ ]

  ```sh
  $ git checkout master
  $ git pull
  $ git tag NEW_RELEASE_TAG
  $ git push origin NEW_RELEASE_TAG 
  ```

## Publication

- [ ] After PR is merged draft PR is expected to appear. Once everyone has signed off, publish the release draft.

