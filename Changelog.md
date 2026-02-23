## Week 23 -30 Feb

- verify and fix Spanish dictionary bug (https://github.com/IntersectMBO/cardano-addresses/issues/317) 
- Fixed cross-compilation (from Linux to Windows) by replacing runtime `git` call in `System.Git.TH` with CPP macro (ie., `GITREV`) defaulting to "unknown" but allowing overriding via `-DGITREV` (https://github.com/IntersectMBO/cardano-addresses/issues/330)