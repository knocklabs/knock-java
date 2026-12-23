# Changelog

## 2.1.0 (2026-12-23)

Full Changelog: [v2.0.0...v2.1.0](https://github.com/knocklabs/knock-java/compare/v2.0.0...v2.1.0)

### Features

* **PLA-4444:** support grants version 2 and new user token grants ([#45](https://github.com/knocklabs/knock-java/issues/45)) ([6683f51](https://github.com/knocklabs/knock-java/commit/6683f51c21d81f8f68202f9a6de2c8c54a2dd44a))

## 2.0.0 (2026-09-30)

Full Changelog: [v1.0.0...v2.0.0](https://github.com/knocklabs/knock-java/compare/v1.0.0...v2.0.0)

### BREAKING CHANGES

* 204 endpoints return nothing, message lists read `items`, guide message actions use the path-less endpoints, `messages().activities()` is removed, and recipient filters accept object references. The SDK now depends on OkHttp 5 and Kotlin stdlib 2.2+. See [MIGRATION.md](MIGRATION.md).

### Features

* modernize SDK against current OpenAPI spec (knock-node parity) ([#40](https://github.com/knocklabs/knock-java/issues/40)) ([d3d321d](https://github.com/knocklabs/knock-java/commit/d3d321db71a178495801bce18af90ea34f120404))


### Build System

* **deps:** bring build, runtime, and test dependencies up to date for 2.0.0 ([#41](https://github.com/knocklabs/knock-java/issues/41)) ([1925443](https://github.com/knocklabs/knock-java/commit/19254433621d0920f0a6d753019954d57753d74d))

## 1.0.0 (2025-05-09)

Full Changelog: [v0.2.10...v1.0.0](https://github.com/knocklabs/knock-java/compare/v0.2.10...v1.0.0)

### Features

* **api:** api update ([690bacd](https://github.com/knocklabs/knock-java/commit/690bacd0ef95b8cf2f19f1863625960d40a96fcf))
* **api:** change bearer to apiKey ([d551d83](https://github.com/knocklabs/knock-java/commit/d551d831c55388387d01f8893cf9296feb00ff44))
* **api:** manual updates ([dc062fa](https://github.com/knocklabs/knock-java/commit/dc062fa71aedd3413d97fb898466d5e60121804f))
* **api:** manual updates ([70c325e](https://github.com/knocklabs/knock-java/commit/70c325e24082e382fa28d173fd659536fd82b11e))
* **api:** manual updates ([a63b672](https://github.com/knocklabs/knock-java/commit/a63b6721aa89122ed7aad6198fe41141ef5a6399))
* **client:** allow providing some params positionally ([70694bc](https://github.com/knocklabs/knock-java/commit/70694bc27236ba551d855f16d261dd9d615c8868))
* update java publishing ([9c7dcda](https://github.com/knocklabs/knock-java/commit/9c7dcda6abcbac6c2ed88e5c4c4be9fc02e7539f))


### Bug Fixes

* compilation errors ([df89e10](https://github.com/knocklabs/knock-java/commit/df89e10864b079c4140c1cfd310ab1611204585b))


### Chores

* **internal:** remove flaky `-Xbackend-threads=0` option ([51c85db](https://github.com/knocklabs/knock-java/commit/51c85db2e6726d5c5c466aa0b140722efd3ba788))
* **internal:** update java toolchain ([a656f21](https://github.com/knocklabs/knock-java/commit/a656f210172b3b57736cb969a2d9a71e04827389))
* sync repo ([320706d](https://github.com/knocklabs/knock-java/commit/320706da86be9bcb13493fdea2aeea93932062c1))
* update SDK settings ([a768a6b](https://github.com/knocklabs/knock-java/commit/a768a6b6dd0ab6757bcb7d356f10d99096ccf792))
* update SDK settings ([e4268c8](https://github.com/knocklabs/knock-java/commit/e4268c8f6a2965e1e99b0ee161ed55acb7d0085e))
* update SDK settings ([7b950c7](https://github.com/knocklabs/knock-java/commit/7b950c7f4e1bea758c8e8c383648aa79d73063ae))
* update SDK settings ([64a3291](https://github.com/knocklabs/knock-java/commit/64a32915952e528c1646cbf932e1b8b794e5d1c7))
