## Create the release PR

- Create a new PR with bumping changes in the following files:

``` 
‎.github/workflows/haskell.yml
cardano-addresses.cabal
```

- Make sure Changelog.md is adjusted according to the changes merged since the last release and the next version section is added

- When the PR is ready to be merged before doing that add a new tag:

```sh
$ git checkout master
$ git pull
$ git tag NEW_RELEASE_TAG
$ git push origin NEW_RELEASE_TAG 
```

## Releasing

- After the new release PR is merged draft PR is expected to appear. 
- Once everyone has signed off, publish the release draft.

