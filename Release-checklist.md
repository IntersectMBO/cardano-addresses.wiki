## Create the release PR

- Create a new PR with bumping changes in the following file:

``` 
cardano-addresses.cabal
```

- Make sure Changelog.md is adjusted according to the changes merged since the last release and the next version section is added

- When the PR is green merge it

## Releasing

- <ins>Prerequisite</ins> (Release bump PR is merged to master)

- Creating and pushing a new tag

```sh
$ git checkout master
$ git pull
$ git tag NEW_RELEASE_TAG
$ git push origin NEW_RELEASE_TAG 
```

Pushing git tag (e.g., git push origin 4.0.4) will trigger the release workflow, and the release job will create a draft GitHub release for that exact tag with the correct Changelog section and artifact names.
 
- Once everyone required have signed off, publish the release draft as release.

