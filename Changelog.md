## Week 23 -30 Feb

- verify and fix Spanish dictionary bug (https://github.com/IntersectMBO/cardano-addresses/issues/317) 
- Fixed cross-compilation (from Linux to Windows) by replacing runtime `git` call in `System.Git.TH` with CPP macro (ie., `GITREV`) defaulting to "unknown" but allowing overriding via `-DGITREV` (https://github.com/IntersectMBO/cardano-addresses/issues/330)
- prepare release workflow for notorizing of macos executables (https://github.com/IntersectMBO/cardano-addresses/pull/334)
- Fix `nix develop` to work smoothly, adding darwin to packages when `nix build`, adding `nix-build` for docker plus docs how to do everything (https://github.com/IntersectMBO/cardano-addresses/pull/333)