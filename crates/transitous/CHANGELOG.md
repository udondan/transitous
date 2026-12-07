# Changelog

## [1.3.0](https://github.com/udondan/transitous/compare/transitous-v1.2.0...transitous-v1.3.0) (2026-12-07)


### Features

* offer post-quantum key exchange (X25519MLKEM768) on HTTPS connections ([79eabb0](https://github.com/udondan/transitous/commit/79eabb0e6be7828a2b755cd3e0725c07158087f6))


### Dependencies

* motis 1.1.0
  * offer post-quantum key exchange (X25519MLKEM768) on HTTPS connections ([79eabb0](https://github.com/udondan/transitous/commit/79eabb0e6be7828a2b755cd3e0725c07158087f6))
* transitous-core 1.0.1

## [1.2.0](https://github.com/udondan/transitous/compare/transitous-v1.1.0...transitous-v1.2.0) (2026-11-27)


### Features

* describe what each MCP tool returns and when to use it ([#29](https://github.com/udondan/transitous/issues/29)) ([e457d3a](https://github.com/udondan/transitous/commit/e457d3a05d5a482432229f5faf0c4c4196f58e7b))

## [1.1.0](https://github.com/udondan/transitous/compare/transitous-v1.0.0...transitous-v1.1.0) (2026-11-27)


### Features

* publish the MCP server to the MCP Registry ([#25](https://github.com/udondan/transitous/issues/25)) ([59ed2ef](https://github.com/udondan/transitous/commit/59ed2ef0c3f880f2a25652b62d04e31c882e1918))

## [1.0.0](https://github.com/udondan/transitous/compare/transitous-v0.1.0...transitous-v1.0.0) (2026-11-27)


### Bug Fixes

* read a time without an offset at the stop, like the results ([#23](https://github.com/udondan/transitous/issues/23)) ([2d302aa](https://github.com/udondan/transitous/commit/2d302aa68b36fde2efccb42d6e2fb62034ca9ebc)), closes [#22](https://github.com/udondan/transitous/issues/22)


### Dependencies

* motis 1.0.0
  * promise a stable API from 1.0.0 ([#21](https://github.com/udondan/transitous/issues/21)) ([2b2c171](https://github.com/udondan/transitous/commit/2b2c17133df6e946e30c6640a1475d0aab15e8bf))
* transitous-core 1.0.0
  * promise a stable API from 1.0.0 ([#21](https://github.com/udondan/transitous/issues/21)) ([2b2c171](https://github.com/udondan/transitous/commit/2b2c17133df6e946e30c6640a1475d0aab15e8bf))
  * read a time without an offset at the stop, like the results ([#23](https://github.com/udondan/transitous/issues/23)) ([2d302aa](https://github.com/udondan/transitous/commit/2d302aa68b36fde2efccb42d6e2fb62034ca9ebc)), closes [#22](https://github.com/udondan/transitous/issues/22)
  * count cancellations as realtime data ([#12](https://github.com/udondan/transitous/issues/12)) ([03aa2af](https://github.com/udondan/transitous/commit/03aa2afced425729e63285cace33d2e63f3d5cc6))

## 0.1.0 (2026-11-26)


### Features

* add the CLI ([#7](https://github.com/udondan/transitous/issues/7)) ([2c5eb3e](https://github.com/udondan/transitous/commit/2c5eb3e7745992c262f74274ac8ff2a838d4fb10))
* add the MCP server on stdio and streamable HTTP ([#8](https://github.com/udondan/transitous/issues/8)) ([afe011b](https://github.com/udondan/transitous/commit/afe011b0622fe4a1513d4a600955ca7fe4526a73))


### Bug Fixes

* report errors of the configuration file and settings with status config_error ([369336f](https://github.com/udondan/transitous/commit/369336f955c3682d5a222fb38c480cd9c045bbeb))
