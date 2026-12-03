# Changelog

All notable changes to this project will be documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).
This changelog is generated automatically based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## [0.5.0](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.7...v0.5.0) (2026-12-03)


### Features

* **deps:** Update Terraform Google Provider to v8 ([#64](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/64)) ([26833cb](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/26833cb6aa9db2d4a3ce06751710104263b9fe81))

## [0.4.7](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.6...v0.4.7) (2026-10-08)


### Bug Fixes

* populate null defaultValue in secure-web-proxy blueprint metadata ([#65](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/65)) ([48d04b8](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/48d04b831147dc5df8fffec245908d8d01d599f9))

## [0.4.6](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.5...v0.4.6) (2026-08-14)


### Bug Fixes

* reverting the changes from #pr56 ([#62](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/62)) ([c2e5dee](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/c2e5dee8a84e1df828a0ef78888524653a7e714b))

## [0.4.5](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.4...v0.4.5) (2026-08-12)


### Bug Fixes

* added new input field exclude_public_ca_set in tls_inspection_policy ([#60](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/60)) ([4d4c44e](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/4d4c44e27706fefcfbf00b3637828e8241ee929f))

## [0.4.4](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.3...v0.4.4) (2026-07-15)


### Bug Fixes

* added lifecycle block for serverTlsPolicy ([#58](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/58)) ([7eade9a](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/7eade9aca0c0011bdb615a46463322c8faa36855))

## [0.4.3](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.2...v0.4.3) (2026-06-12)


### Bug Fixes

* implement explicit replacement trigger for SWP Service Attachments ([#56](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/56)) ([4fda9dc](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/4fda9dc8c843de05517884a0ebb90c6cd04560a6))

## [0.4.2](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.1...v0.4.2) (2026-06-05)


### Bug Fixes

* added new input field ([#54](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/54)) ([b89bba6](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/b89bba69aac1e1862567db2e12303dcea1044ea3))

## [0.4.1](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.4.0...v0.4.1) (2026-06-01)


### Bug Fixes

* added support for trust_config in tls_inpection_policy ([#52](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/52)) ([2a824fa](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/2a824fa73a9cbd6a3b0212740e2d58c5e93fdf1f))

## [0.4.0](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.3.1...v0.4.0) (2026-03-30)


### Features

* added server tls policy for swp ([#48](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/48)) ([824713d](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/824713dc71043e73175b139682d29bc8356acbec))


### Bug Fixes

* added connection cas ([#47](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/47)) ([4e19a72](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/4e19a721ea67cee6c3aa95ddbf213dc4bd5acea4))

## [0.3.1](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.3.0...v0.3.1) (2026-03-16)


### Bug Fixes

* added tls_inpsection_enabled input field for rules ([#44](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/44)) ([3e9d927](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/3e9d92787aad2628869de63668da609377b4bee9))

## [0.3.0](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.2.1...v0.3.0) (2026-03-11)


### ⚠ BREAKING CHANGES

* **certificate:** add certificate manager integration and self-signed certificate support ([#42](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/42))

### Features

* **certificate:** add certificate manager integration and self-signed certificate support ([#42](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/42)) ([74ab713](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/74ab713d4807a43ea7e0cad5dcf644cac4a9b8c2))

## [0.2.1](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.2.0...v0.2.1) (2026-02-25)


### Bug Fixes

* updated connection details with vpc module ([#40](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/40)) ([d66ba0e](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/d66ba0ecd64a5345a4b038f3ae3153f13ef8e51e))

## [0.2.0](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.1.1...v0.2.0) (2026-02-24)


### ⚠ BREAKING CHANGES

* added new resource ,upgraded the version, added next_hop_routing_mode and made the modules adc compliant ([#39](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/39))

### Features

* added new resource ,upgraded the version, added next_hop_routing_mode and made the modules adc compliant ([#39](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/39)) ([2ca659e](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/2ca659efe9270fb0d9e1d66e41793f07a9d7cdb7))
* **deps:** Update Terraform Google Provider to v7 (major) ([#21](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/21)) ([741144a](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/741144a54805a9cd08d8b943a099c637d1ad9b1d))

## [0.1.1](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/compare/v0.1.0...v0.1.1) (2025-12-11)


### Bug Fixes

* version.tf and integration test ([#7](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/issues/7)) ([47dec76](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/47dec7698a888bbcf9021b619c6204d6a4095cac))

## 0.1.0 (2024-02-21)


### Features

* add the .github and docker ignore files ([a4c6ed8](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/a4c6ed81b45e6282c9bcd7d1b1b810536045b1cd))
* inital commit for cft module ([36a7875](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/36a7875177654eaab27a1118637b653504313d06))


### Bug Fixes

* update copyrights and remove redundant gitignores ([2181747](https://github.com/GoogleCloudPlatform/terraform-google-secure-web-proxy/commit/21817472a87245219226aa58be6011614f0c3505))

## [0.1.0](https://github.com/terraform-google-modules/terraform-google-secure-web-proxy/releases/tag/v0.1.0) - 20XX-YY-ZZ

### Features

- Initial release

[0.1.0]: https://github.com/terraform-google-modules/terraform-google-secure-web-proxy/releases/tag/v0.1.0
