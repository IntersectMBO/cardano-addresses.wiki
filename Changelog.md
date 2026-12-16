## Weeks 30 November - 20 December

- bumping github actions and node [PR-526-PR-529], [532], [534], [537-538]
- required validation strengthening [PR-530](https://github.com/IntersectMBO/cardano-addresses/pull/530)
- `requiredAll` validation strengthening [PR-531](https://github.com/IntersectMBO/cardano-addresses/pull/531)
- improving `serializedScript` [PR-533](https://github.com/IntersectMBO/cardano-addresses/pull/533)
- improving `addrType` [PR-535](https://github.com/IntersectMBO/cardano-addresses/pull/535)
- making `WASM CI` green [PR-536](https://github.com/IntersectMBO/cardano-addresses/pull/536)
- timelock edge cases [PR-539](https://github.com/IntersectMBO/cardano-addresses/pull/539)

## Weeks 17 November - 29 November

- revisit impl of payToHash [PR-520](https://github.com/IntersectMBO/cardano-addresses/pull/520)
- add separator check [PR-521](https://github.com/IntersectMBO/cardano-addresses/pull/521)
- cli fix [PR-523](https://github.com/IntersectMBO/cardano-addresses/pull/523)
- CI improvements [PR-524](https://github.com/IntersectMBO/cardano-addresses/pull/524)
- bump to 4.2.0 [PR-525](https://github.com/IntersectMBO/cardano-addresses/pull/525)

## Week 9 November - 16 November

- bolster requireSomeOf [PR-511](https://github.com/IntersectMBO/cardano-addresses/pull/511)
- add pure pool gap api [PR-512](https://github.com/IntersectMBO/cardano-addresses/pull/512)
- CI improvements [PR-513](https://github.com/IntersectMBO/cardano-addresses/pull/513)
- improve timelock validation [PR-514](https://github.com/IntersectMBO/cardano-addresses/pull/514)
- improve fromJSON bounds validation [PR-515](https://github.com/IntersectMBO/cardano-addresses/pull/515)
- hone bech32 usage [PR-516](https://github.com/IntersectMBO/cardano-addresses/pull/516)
- make script comparison more comprehnesive [PR-517](https://github.com/IntersectMBO/cardano-addresses/pull/517)
- network tag wrapping [PR-518](https://github.com/IntersectMBO/cardano-addresses/pull/518)
- add pool gap CLI [PR-519](https://github.com/IntersectMBO/cardano-addresses/pull/519)

## Week 2 November - 8 November

- bolster nextIndex [PR-510](https://github.com/IntersectMBO/cardano-addresses/pull/510)

## Week 18 October  - 25 October

- CI improvements [PR-500](https://github.com/IntersectMBO/cardano-addresses/pull/500), [PR-501](https://github.com/IntersectMBO/cardano-addresses/pull/501)
- creating/finetuning new/old issues to be part of the next release:
  1. https://github.com/IntersectMBO/cardano-addresses/issues/283
  2. https://github.com/IntersectMBO/cardano-addresses/issues/502
- reviewing and adjusting security patches

## Week 11 October  - 17 October

- tons of dependency updates and security patches that remove vulnerabilities 
  1.  tinypool manual fix [PR-489](https://github.com/IntersectMBO/cardano-addresses/pull/489)
  2.  override http-cache-semantics to 4.3.0 manual fix [PR-490](https://github.com/IntersectMBO/cardano-addresses/pull/490)
  3.  brace manual fix [PR-491](https://github.com/IntersectMBO/cardano-addresses/pull/491) 
  4.  serialize js manual fix [PR-492](https://github.com/IntersectMBO/cardano-addresses/pull/492)
  5.  minimatch manual fix [PR-493](https://github.com/IntersectMBO/cardano-addresses/pull/493)
  6.  uuid manual fix [PR-494](https://github.com/IntersectMBO/cardano-addresses/pull/494)
  7.  postcss manual fix [PR-495](https://github.com/IntersectMBO/cardano-addresses/pull/495)
- exposing main features better in front page and readme [PR-486](https://github.com/IntersectMBO/cardano-addresses/pull/486)
- Improve `inspect` cmd  [PR-487](https://github.com/IntersectMBO/cardano-addresses/pull/487)
- Enhance cmd input flexibility  [PR-488](https://github.com/IntersectMBO/cardano-addresses/pull/488)
- release `4.1.0` [PR-496](https://github.com/IntersectMBO/cardano-addresses/pull/496)

## Week 3 October  - 10 October

- tons of dependency updates and security patches
- polishing CI [PR-478](https://github.com/IntersectMBO/cardano-addresses/pull/478) [PR-481](https://github.com/IntersectMBO/cardano-addresses/pull/481)
- making `--help` function more coherent, up to date and user/agent friendly [PR-484](https://github.com/IntersectMBO/cardano-addresses/pull/484)
- making byron parser more accurate [PR-485](https://github.com/IntersectMBO/cardano-addresses/pull/485)

## Week 24 August  - 30 August 

- Make script parsers more controlled at huge numbers and boundaries [PR-458](https://github.com/IntersectMBO/cardano-addresses/pull/458)
- Bolstering RequireSomeOf [PR-459](https://github.com/IntersectMBO/cardano-addresses/pull/459)
- Bolstering bech32 decode handling [PR-460](https://github.com/IntersectMBO/cardano-addresses/pull/460)


## Week 10 August  - 17 August 

- Add C header files to extra-source-files [PR-453](https://github.com/IntersectMBO/cardano-addresses/pull/453)
- Reject shared-wallet script templates whose cosigners object contains two entries that resolve to the same cosigner slot, instead of letting Map.fromList silently discard one participant's extended public key [PR-454](https://github.com/IntersectMBO/cardano-addresses/pull/454)
- Add docs showing how via ZKP Cardano key could be proved  [PR-455](https://github.com/IntersectMBO/cardano-addresses/pull/455), [PR-457](https://github.com/IntersectMBO/cardano-addresses/pull/457)
- Release `4.0.8` [PR-456](https://github.com/IntersectMBO/cardano-addresses/pull/456)


## Week 6 July - 12 July 

- Handle cbor trailling bytes/leftovers/crc32 stricker [PR-437](https://github.com/IntersectMBO/cardano-addresses/pull/437)
- Do not allow negative derivation path for indices [PR-438](https://github.com/IntersectMBO/cardano-addresses/pull/438)
- Solve [Issue-287](https://github.com/IntersectMBO/cardano-addresses/issues/287) via [PR-439](https://github.com/IntersectMBO/cardano-addresses/pull/439)
- Release `4.0.7` [PR-440](https://github.com/IntersectMBO/cardano-addresses/pull/440)

## Week 22 June - 27 June 

- many JS security fixes merged
- handle timelock script boundaries in codebase [PR-435](https://github.com/IntersectMBO/cardano-addresses/pull/435)
- Release `4.0.6` [PR-436](https://github.com/IntersectMBO/cardano-addresses/pull/436)

## Week 1 June - 8 June

-  full Word domain is no longer allowed for RequireSomeOf coefficient and Cosigner number — the upper bound is now maxBound @Int everywhere [PR-428](https://github.com/IntersectMBO/cardano-addresses/pull/428)
- Release `4.0.5` [PR-429](https://github.com/IntersectMBO/cardano-addresses/pull/429) 
- simplifying releasing even more (and documenting it) - now we can do it in less than hour

## Week 25 May - 31 May

- relax N in `RequiredSomeOf` in Script to accommodate the possible number of participants above 255. Add data constructor `BigNInRequiredSomeOf` to `ErrRecommendedValidateScript` [PR-426](https://github.com/IntersectMBO/cardano-addresses/pull/426)
- relax the number of `Cosigner` to accommodate the possible number of participants above 255. Add `BigCosignerNumber` constructor to `ErrValidateScriptTemplate` [PR-426](https://github.com/IntersectMBO/cardano-addresses/pull/426)
- Release `4.0.4` [PR-427](https://github.com/IntersectMBO/cardano-addresses/pull/427) 

## Week 18 May - 24 May

- making a new release 4.0.3 [PR-419](https://github.com/IntersectMBO/cardano-addresses/pull/419), [PR-420](https://github.com/IntersectMBO/cardano-addresses/pull/420)
- updating release preparation notes in [Wiki](https://github.com/IntersectMBO/cardano-addresses/issues/362)
- small fixes to WASM CI life cycle [PR-421](https://github.com/IntersectMBO/cardano-addresses/pull/421)
- updating release workflow in CI [PR-422](https://github.com/IntersectMBO/cardano-addresses/pull/422), [PR-424](https://github.com/IntersectMBO/cardano-addresses/pull/424), [PR-425](https://github.com/IntersectMBO/cardano-addresses/pull/425)

## Week 4 May - 10 May

- adding support for ghc 9.14 [PR-415](https://github.com/IntersectMBO/cardano-addresses/pull/415)

## Week 27 Apr - 3 May

- resurrecting hydra CI plus required nix fixing [PR-407](https://github.com/IntersectMBO/cardano-addresses/pull/407)
- CI improvements plus fixing [PR-409](https://github.com/IntersectMBO/cardano-addresses/pull/409), [PR-410](https://github.com/IntersectMBO/cardano-addresses/pull/410), [PR-411](https://github.com/IntersectMBO/cardano-addresses/pull/411), [PR-412](https://github.com/IntersectMBO/cardano-addresses/pull/412), [PR-413](https://github.com/IntersectMBO/cardano-addresses/pull/413), [PR-414](https://github.com/IntersectMBO/cardano-addresses/pull/414)


## Week 20 Apr - 26 Apr

- WebAssembly app and workflow fixing [PR-400](https://github.com/IntersectMBO/cardano-addresses/pull/400)
- docs workflow fixing [PR-401](https://github.com/IntersectMBO/cardano-addresses/pull/401), [PR-402](https://github.com/IntersectMBO/cardano-addresses/pull/402), [PR-403](https://github.com/IntersectMBO/cardano-addresses/pull/403), [PR-404](https://github.com/IntersectMBO/cardano-addresses/pull/404)

## Week 14 Apr - 19 Apr

- adding WASM target along with the separate CI workflow: [PR-395](https://github.com/IntersectMBO/cardano-addresses/pull/395)
- routine security patches 
- integrating WebAssembly section and app to docs [PR-398](https://github.com/IntersectMBO/cardano-addresses/pull/398), [PR-399](https://github.com/IntersectMBO/cardano-addresses/pull/399)

## Week 6 Apr - 13 Apr

- centralizing cryptographic primitives in one module (for more transparency and future webassembly handling): [PR-394](https://github.com/IntersectMBO/cardano-addresses/pull/394)

## Week 30 Mar - 5 Apr

- Simplifying CI nix workflow reusing devx: [PR-333](https://github.com/IntersectMBO/cardano-addresses/issues/333)
- Final review with Moritz and manual checking: [PR-333](https://github.com/IntersectMBO/cardano-addresses/issues/333)
- Slimming down CI checks of hydra jobs as they are now redundant: [PR-333](https://github.com/IntersectMBO/cardano-addresses/issues/333)

## Week 16 - 22 Mar

- Making nix rely on devx: [PR-333](https://github.com/IntersectMBO/cardano-addresses/issues/333)
- Add proper nix workflows and docs how to cross-compile: [PR-333](https://github.com/IntersectMBO/cardano-addresses/issues/333)

## Week 2 - 8 Mar

- Making haddock and test coverage working correctly, stylistic restyling, adding links and sections: [PR-365](https://github.com/IntersectMBO/cardano-addresses/issues/365), [PR-366](https://github.com/IntersectMBO/cardano-addresses/issues/366), [PR-367](https://github.com/IntersectMBO/cardano-addresses/issues/367), [PR-368](https://github.com/IntersectMBO/cardano-addresses/issues/368), [PR-369](https://github.com/IntersectMBO/cardano-addresses/issues/369), [PR-370](https://github.com/IntersectMBO/cardano-addresses/issues/370), [PR-371](https://github.com/IntersectMBO/cardano-addresses/pull/371), [PR-372](https://github.com/IntersectMBO/cardano-addresses/pull/372), [PR-373](https://github.com/IntersectMBO/cardano-addresses/pull/373), [PR-374](https://github.com/IntersectMBO/cardano-addresses/pull/374), [PR-375](https://github.com/IntersectMBO/cardano-addresses/pull/375), [PR-376](https://github.com/IntersectMBO/cardano-addresses/pull/376), [PR-377](https://github.com/IntersectMBO/cardano-addresses/pull/377), [PR-378](https://github.com/IntersectMBO/cardano-addresses/pull/378), [PR-379](https://github.com/IntersectMBO/cardano-addresses/pull/379), [PR-380](https://github.com/IntersectMBO/cardano-addresses/pull/380)
- Handle CI caches better [PR-381](https://github.com/IntersectMBO/cardano-addresses/pull/381)
- Improving test coverage report deployment: [PR-383](https://github.com/IntersectMBO/cardano-addresses/pull/383), [PR-385](https://github.com/IntersectMBO/cardano-addresses/pull/385), [PR-386](https://github.com/IntersectMBO/cardano-addresses/pull/386), [PR-387](https://github.com/IntersectMBO/cardano-addresses/pull/387)
- More stylistic improvements to README badges, links and revising CODEOWNERS according to realities [PR-388](https://github.com/IntersectMBO/cardano-addresses/pull/388), [PR-389](https://github.com/IntersectMBO/cardano-addresses/pull/389), [PR-390](https://github.com/IntersectMBO/cardano-addresses/pull/390)


## Week 23 - 30 Feb

- Verify and fix Spanish dictionary bug [PR-317](https://github.com/IntersectMBO/cardano-addresses/issues/317) 
- Fixed cross-compilation (from Linux to Windows) by replacing runtime `git` call in `System.Git.TH` with CPP macro (ie., `GITREV`) defaulting to "unknown" but allowing overriding via `-DGITREV` [PR-318](https://github.com/IntersectMBO/cardano-addresses/issues/330)
- Prepare release workflow for notorizing of macos executables [PR-319](https://github.com/IntersectMBO/cardano-addresses/pull/334)
- Fix `nix develop` to work smoothly, adding darwin to packages when `nix build`, adding `nix-build` for docker plus docs how to do everything [PR-333](https://github.com/IntersectMBO/cardano-addresses/pull/333)
- Add Docusaurus support, boost GH workflows and reorganize documentation: [PR-335](https://github.com/IntersectMBO/cardano-addresses/pull/335), [PR-336](https://github.com/IntersectMBO/cardano-addresses/pull/336), [PR-337](https://github.com/IntersectMBO/cardano-addresses/pull/337), [PR-338](https://github.com/IntersectMBO/cardano-addresses/pull/338), [PR-339](https://github.com/IntersectMBO/cardano-addresses/pull/339), [PR-340](https://github.com/IntersectMBO/cardano-addresses/pull/340), [PR-341](https://github.com/IntersectMBO/cardano-addresses/pull/341), [PR-342](https://github.com/IntersectMBO/cardano-addresses/pull/342), [PR-343](https://github.com/IntersectMBO/cardano-addresses/pull/343), [PR-344](https://github.com/IntersectMBO/cardano-addresses/pull/344), [PR-345](https://github.com/IntersectMBO/cardano-addresses/pull/345), [PR-346](https://github.com/IntersectMBO/cardano-addresses/pull/346), [PR-347](https://github.com/IntersectMBO/cardano-addresses/pull/347), [PR-348](https://github.com/IntersectMBO/cardano-addresses/pull/348), [PR-349](https://github.com/IntersectMBO/cardano-addresses/pull/349), [PR-350](https://github.com/IntersectMBO/cardano-addresses/pull/350), [PR-351](https://github.com/IntersectMBO/cardano-addresses/pull/351), [PR-352](https://github.com/IntersectMBO/cardano-addresses/pull/352), [PR-353](https://github.com/IntersectMBO/cardano-addresses/pull/353), [PR-354](https://github.com/IntersectMBO/cardano-addresses/pull/354), [PR-355](https://github.com/IntersectMBO/cardano-addresses/pull/355), [PR-356](https://github.com/IntersectMBO/cardano-addresses/pull/356), [PR-357](https://github.com/IntersectMBO/cardano-addresses/pull/357), [PR-358](https://github.com/IntersectMBO/cardano-addresses/pull/358), [PR-359](https://github.com/IntersectMBO/cardano-addresses/pull/359), [PR-360](https://github.com/IntersectMBO/cardano-addresses/pull/360), [PR-361](https://github.com/IntersectMBO/cardano-addresses/pull/361), [PR-362](https://github.com/IntersectMBO/cardano-addresses/pull/362), [PR-363](https://github.com/IntersectMBO/cardano-addresses/pull/363), [PR-364](https://github.com/IntersectMBO/cardano-addresses/pull/364)