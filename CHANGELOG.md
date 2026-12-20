# Changelog

## [1.13.0](https://github.com/tkightly/shared-workflows/compare/v1.12.3...v1.13.0) (2026-12-20)


### Features

* add a gate workflow for rulesets to require ([3f845bd](https://github.com/tkightly/shared-workflows/commit/3f845bdaffce0b316afa1a4a7db3cd7fea613e2d))
* add a gate workflow for rulesets to require ([90fd918](https://github.com/tkightly/shared-workflows/commit/90fd918ae1f6f0547c7707637d85db1aa04005d8))


### Bug Fixes

* look twice before deciding, even when there are no other checks ([39fd0e5](https://github.com/tkightly/shared-workflows/commit/39fd0e5dafb83176a0c8d3d9f04a7d4aeb5cdca4))

## [1.12.3](https://github.com/tkightly/shared-workflows/compare/v1.12.2...v1.12.3) (2026-12-15)


### Bug Fixes

* install the Docker Compose plugin when the runner lacks it ([8704654](https://github.com/tkightly/shared-workflows/commit/87046548e25108238f2923f45be97525f16f134e))
* install the Docker Compose plugin when the runner lacks it ([75d954c](https://github.com/tkightly/shared-workflows/commit/75d954cb08b51c509c2fbf058effbcf283d4eae6))

## [1.12.2](https://github.com/tkightly/shared-workflows/compare/v1.12.1...v1.12.2) (2026-12-14)


### Bug Fixes

* install yq when the runner lacks it ([8b33163](https://github.com/tkightly/shared-workflows/commit/8b3316341d36dcb11157347677490b75f620cc8f))

## [1.12.1](https://github.com/tkightly/shared-workflows/compare/v1.12.0...v1.12.1) (2026-12-14)


### Bug Fixes

* install gcc and gh when the runner lacks them ([bc1b7e4](https://github.com/tkightly/shared-workflows/commit/bc1b7e4ad9b1703da1c79308ad7fbe32102864f7))
* install gcc and gh when the runner lacks them ([7030efa](https://github.com/tkightly/shared-workflows/commit/7030efa25e35ed4542098b1e3aa4bc5c2fdb69f6))

## [1.12.0](https://github.com/tkightly/shared-workflows/compare/v1.11.0...v1.12.0) (2026-12-14)


### Features

* add runner input to choose the runner label ([8cb728d](https://github.com/tkightly/shared-workflows/commit/8cb728db6b2e3b04670541b2f382273078a2ba9a))
* add runner input to choose the runner label ([eb30a53](https://github.com/tkightly/shared-workflows/commit/eb30a534e5bfc462c8695709a348a997d7f409c2))

## [1.11.0](https://github.com/tkightly/shared-workflows/compare/v1.10.0...v1.11.0) (2026-12-14)


### Features

* **docker-image:** skip latest/sha builds on plain pushes to the default branch; release builds (version set) still run; opt back in with run-on-default-branch ([64ae471](https://github.com/tkightly/shared-workflows/commit/64ae471a03893db47e57d0b3cc9b428c44cf2a14))
* skip check workflows (compose-config, go-test, go-lint, playwright, kustomize-check) on pushes to the default branch; opt back in with run-on-default-branch ([64ae471](https://github.com/tkightly/shared-workflows/commit/64ae471a03893db47e57d0b3cc9b428c44cf2a14))

## [1.10.0](https://github.com/tkightly/shared-workflows/compare/v1.9.0...v1.10.0) (2026-12-13)


### Features

* **kustomize-check:** skip a pending release's images instead of waiting for them ([abe2a25](https://github.com/tkightly/shared-workflows/commit/abe2a2544e81a21597e27c4418d3224b377a8b98))
* pending-release workflow and kustomize-check image wait, for deploying release tags ([534c8f4](https://github.com/tkightly/shared-workflows/commit/534c8f4d20918365bc4d7f6dc8331f147c9b39d0))
* pending-release workflow and kustomize-check pending-release skip, for deploying release tags ([24c4ade](https://github.com/tkightly/shared-workflows/commit/24c4adecfeb040822da81e0b6697967d5d7b1587))

## [1.9.0](https://github.com/tkightly/shared-workflows/compare/v1.8.0...v1.9.0) (2026-12-02)


### Features

* **docker-image:** warn on Trivy findings instead of failing ([f6fdbfc](https://github.com/tkightly/shared-workflows/commit/f6fdbfcf0255f5bfb3c963932c1d409d524c859a))
* **docker-image:** warn on Trivy findings instead of failing ([33f5ee3](https://github.com/tkightly/shared-workflows/commit/33f5ee36e19ee3edde14729db853ae96cbdffaab))

## [1.8.0](https://github.com/tkightly/shared-workflows/compare/v1.7.1...v1.8.0) (2026-12-02)


### Features

* **docker-image:** scan the image with Trivy before pushing ([70132c0](https://github.com/tkightly/shared-workflows/commit/70132c0ee8d5fb44868e6e536752055f602a791e))

## [1.7.1](https://github.com/tkightly/shared-workflows/compare/v1.7.0...v1.7.1) (2026-11-30)


### Bug Fixes

* **kustomize-check:** find the kustomization file without ls ([599f254](https://github.com/tkightly/shared-workflows/commit/599f2547b3a06514c665d92afe652196bb1c0054))
* **kustomize-check:** only take string image fields ([f14a65c](https://github.com/tkightly/shared-workflows/commit/f14a65cabebf071ab021b27d18b270c374790c67))
* **kustomize-check:** skip kustomizations that only hold generators ([033202f](https://github.com/tkightly/shared-workflows/commit/033202f5dbe26fca2b2d155c686e80a5bca2c11e))
* **kustomize-check:** skip kustomizations that only hold generators ([76d25dc](https://github.com/tkightly/shared-workflows/commit/76d25dcb92a5ec1a42075a836f9a61a7557d3866))

## [1.7.0](https://github.com/tkightly/shared-workflows/compare/v1.6.0...v1.7.0) (2026-11-29)


### Features

* add a kustomize-check reusable workflow ([0f94ee4](https://github.com/tkightly/shared-workflows/commit/0f94ee45bc2adbb052d04eb7051506fe2b05eefc))
* add a kustomize-check reusable workflow ([7d91acb](https://github.com/tkightly/shared-workflows/commit/7d91acb80b169fde7db69c22405e7c12af3f5e42))

## [1.6.0](https://github.com/tkightly/shared-workflows/compare/v1.5.0...v1.6.0) (2026-11-29)


### Features

* deploy-tag workflow (release images → kustomize newTag, via auto-merged PR) ([01e2bf2](https://github.com/tkightly/shared-workflows/commit/01e2bf2a94d0013eab151e5af752f16ed72b67a7))
* deploy-tag workflow to roll a new image tag out through the kustomize overlay ([9d52425](https://github.com/tkightly/shared-workflows/commit/9d524250025656e9eefa5ba3246230515022e1fd))
* **deploy-tag:** several images in one PR; document the release pattern ([e177a4f](https://github.com/tkightly/shared-workflows/commit/e177a4f4c655a6e3400d2cbd883b5feac4b73bc0))

## [1.5.0](https://github.com/tkightly/shared-workflows/compare/v1.4.0...v1.5.0) (2026-11-22)


### Features

* **docker-image:** add version input for semver image tags ([c4e45c2](https://github.com/tkightly/shared-workflows/commit/c4e45c2f3dcf24e3dd69fee54671994dc22ad285))
* **docker-image:** add version input for semver image tags ([5e3c2a4](https://github.com/tkightly/shared-workflows/commit/5e3c2a4f81ed35adf6dc5ac41bb80f0f093c91ac))

## [1.4.0](https://github.com/tkightly/shared-workflows/compare/v1.3.0...v1.4.0) (2026-11-22)


### Features

* add go-lint reusable workflow ([ca44bdb](https://github.com/tkightly/shared-workflows/commit/ca44bdb09c2f38b2aa099f60206668a2dbc7dcf2))
* add go-lint reusable workflow ([8f079e7](https://github.com/tkightly/shared-workflows/commit/8f079e7bbb48804fb982140aac1b5ed0f599a741))
* add release-please reusable workflow ([cf4b9b0](https://github.com/tkightly/shared-workflows/commit/cf4b9b0b082382f3afbb25f4b03fd1c863c60d17))
* add release-please reusable workflow ([a959b20](https://github.com/tkightly/shared-workflows/commit/a959b20e34360ade6c33a846ad78428aa9e0ce4b))
