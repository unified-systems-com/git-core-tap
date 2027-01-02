# Changelog

## [0.3.1](https://github.com/unified-systems-com/git-core-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([8580e24](https://github.com/unified-systems-com/git-core-tap/commit/8580e24df94e95eeffa1e957412f671d2b41c001))
* require tap 0.10.0 ([c8a8355](https://github.com/unified-systems-com/git-core-tap/commit/c8a8355efe31925390864188860c45a483560f01))

## [0.3.0](https://github.com/unified-systems-com/git-core-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([c788b68](https://github.com/unified-systems-com/git-core-tap/commit/c788b68f9a7ad054af199e8c25cdfec0cb7de5ed))

## [0.2.1](https://github.com/unified-systems-com/git-core-tap/compare/v0.2.0...v0.2.1) (2026-12-07)


### Bug Fixes

* raise the tap floor to v0.7.1 (tap[#1760](https://github.com/unified-systems-com/git-core-tap/issues/1760)) ([d3b5755](https://github.com/unified-systems-com/git-core-tap/commit/d3b5755dc3e5e131397de6f818b4fa2874c2023f))
* raise the tap floor to v0.7.1 (tap[#1760](https://github.com/unified-systems-com/git-core-tap/issues/1760)) ([ed5ce8f](https://github.com/unified-systems-com/git-core-tap/commit/ed5ce8f7c664c912cf12c8272f1890361c1f14c7))

## [0.2.0](https://github.com/unified-systems-com/git-core-tap/compare/v0.1.4...v0.2.0) (2026-11-29)


### ⚠ BREAKING CHANGES

* needs TAP >= 0.6.0; a database holding the pre-reset git_core chain must be reloaded.

### Features

* reset to one 0001_baseline at the TAP 0.6.0 floor ([07fd8d6](https://github.com/unified-systems-com/git-core-tap/commit/07fd8d68f851be3975c15341a0da3de7ec35d5d3))


### Bug Fixes

* mint the kernel fixture's synthetic ids from SHA-256, and keep migrations out of Sonar's duplication gate ([b44c593](https://github.com/unified-systems-com/git-core-tap/commit/b44c5932fd8655fe4b7c7e5ad672066183b7ac2e))

## [0.1.4](https://github.com/unified-systems-com/git-core-tap/compare/v0.1.3...v0.1.4) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([4b1649e](https://github.com/unified-systems-com/git-core-tap/commit/4b1649e1e3d2ddc53a5cce31f0b9e25d7eadfa65))
* ship the history event-time migration on the tap v0.5.0 floor ([e32d897](https://github.com/unified-systems-com/git-core-tap/commit/e32d89756e09082ae60a16287afb89dc53794ea4))

## [0.1.3](https://github.com/unified-systems-com/git-core-tap/compare/v0.1.2...v0.1.3) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([554e811](https://github.com/unified-systems-com/git-core-tap/commit/554e811bc4d375d4332547e8dde93efd078d60db))
* declare event time for every model (tap v0.4.7) ([6b26c0d](https://github.com/unified-systems-com/git-core-tap/commit/6b26c0d653a550629bdb75812ff9943f18d74f13))
* tap v0.4.9 — spine copies migration, format "1" documents ([c901629](https://github.com/unified-systems-com/git-core-tap/commit/c901629ce417c2fed788dd581d8474f9cf079002))
* tap v0.4.9 — spine copies migration, format "1" documents ([da511ea](https://github.com/unified-systems-com/git-core-tap/commit/da511ead3a06dfd77e7176be897a02a9f948848a))

## [0.1.2](https://github.com/unified-systems-com/git-core-tap/compare/v0.1.1...v0.1.2) (2026-11-16)


### Features

* declare Dimension nodes for this plugin's dimension keys ([#36](https://github.com/unified-systems-com/git-core-tap/issues/36)) ([c0b4461](https://github.com/unified-systems-com/git-core-tap/commit/c0b446155e049ee8fafe82820fc9b6082f80af44))
* **dimensions:** drop git.object, define git.host as the partition key [via double-tap-git-serious] ([#13](https://github.com/unified-systems-com/git-core-tap/issues/13)) ([23bc4d0](https://github.com/unified-systems-com/git-core-tap/commit/23bc4d07c4c2c609549200bae9b848ae6a15b7fd))


### Bug Fixes

* **boot:** pin the commit beside every git source's rev in the CI record ([d26f68c](https://github.com/unified-systems-com/git-core-tap/commit/d26f68cfc2b33b299cff7fd92e250f28c54e9008))
* **boot:** pin the commit beside every git source's rev in the CI record [via bom-bom] ([f357422](https://github.com/unified-systems-com/git-core-tap/commit/f357422b8c417bbb6e1c0b9dc1212b49bc695c04))
* remove the retired git.object key from existing rows ([15e1ec2](https://github.com/unified-systems-com/git-core-tap/commit/15e1ec22712a0823d70cfccf1e18ac69bf734572))
* remove the retired git.object key from existing rows ([d7fa8ff](https://github.com/unified-systems-com/git-core-tap/commit/d7fa8ff1177a799b57f25a8c26e2692e99d9c9c7))


### Documentation

* state the upgrade order for the git.object cleanup, and why it is not run_before ([d8245ff](https://github.com/unified-systems-com/git-core-tap/commit/d8245fff4f141de9a7f7415cff4251a29252b61a))
