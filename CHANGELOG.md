## [1.0.1](https://github.com/ContinuousSecurityTooling/ajv-cli/compare/v1.0.0...v1.0.1) (2026-12-16)


### Bug Fixes

* **deps:** update dependency glob to v14 [security] ([ffa3768](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/ffa37681e05571170850c925a612585fe34c766b))



# [1.0.0](https://github.com/ContinuousSecurityTooling/ajv-cli/compare/v0.2.3...v1.0.0) (2026-09-14)


### Features

* Adding https support ([266e40f](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/266e40fd542e3dc6bfabf0886a9a2fbbe90e037b)), closes [#47](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/47)



## [0.2.3](https://github.com/ContinuousSecurityTooling/ajv-cli/compare/v0.2.2...v0.2.3) (2026-06-10)


### Bug Fixes

* **deps:** update dependency glob to v13 ([d64affc](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/d64affc0b39a3fd020d5563f35f67afe0d53fd55))


### Features

* Adding CodeClimate Output ([f4eb390](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/f4eb39032e0ae8846a470b5e237d7f0dcbd9db85)), closes [#7](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/7)



## [0.2.2](https://github.com/ContinuousSecurityTooling/ajv-cli/compare/v0.2.1...v0.2.2) (2025-10-18)


### Bug Fixes

* **deps:** update dependency glob to v11.0.3 ([619049a](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/619049a4d4036c867fe44b984339e5e2b1f0d011))



## [0.2.1](https://github.com/ContinuousSecurityTooling/ajv-cli/compare/v0.2.0...v0.2.1) (2025-04-28)


### Bug Fixes

* **CLI:** Allow regex CLI option ([934bbab](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/934bbabbec9fa8b7c432535d23e13b0a8e9208ac))
* **deps:** update dependency glob to v11.0.2 ([be448f8](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/be448f8cacae185ee5b4341ce9db1eb033d33102))
* **Gitlab:** Correcting support for JSON 2020 Draft with Regex ([0697793](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/06977932f68d8027d38e8211764a4b9becfff999))



# 0.2.0 (2025-04-09)


### Bug Fixes

* **deps:** update dependency fast-json-patch to v3 ([b34a751](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/b34a7511ad17af7f176fe50aa645e3f51242759a))
* **deps:** update dependency glob to v11 ([be25850](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/be25850338e2cbfac635c94227cf18c2cace9576))
* set `$data` option in the presence of the `--data` switch ([8c440a5](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/8c440a564fb712b3a2ed93d443e561117ab036b6)), closes [#93](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/93)


### Features

* compile schema to standalone module exporting validation function using ajv-pack, closes [#1](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/1) ([e303d61](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/e303d61b6be5fda212c63e5e5c0e8f38ec793095))
* custom keywords/formats, [#17](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/17), [#18](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/18) ([666dad7](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/666dad73579ded698b8b3f63fad94973b5dc6e22))
* **Docker:** Adding docker image for running ([c282963](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/c28296328e70d1b16a4cd2d1f7610b24074766fe))
* **Docker:** Finalize docker usage ([d534fc1](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/d534fc1e312dc343328d6191ffc01ddf8302b5fd))
* help for "migrate" command ([f1bd6d2](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/f1bd6d2c4413e61591ee04b6c514063ab0ca3586))
* migrate schema to draft-06 ([74c61bc](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/74c61bcbfb42c1e47026ca264dc14503b32f56eb))
* option inline-refs; fixed options with value "false", closes [#19](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/19) ([62b0ba3](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/62b0ba3bd429ac9751a7cba4d979fb0a385e2f11))
* options -o and -c added to help ([eda7450](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/eda74505403c6e4749a2127b1e8c0e9b11947939))
* options supported by Ajv 5.0 ([cce95e6](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/cce95e6dfc475cb3d51bd2a2e6c0131ae950fdde))
* support `json5` & `yaml` file types ([974d686](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/974d6864f56abd8428671874b56127873779e1d0))
* support draft-04 meta-schema by default, closes [#28](https://github.com/ContinuousSecurityTooling/ajv-cli/issues/28) ([a297a43](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/a297a430376b3e127d45df48ff832439fe11bda1))
* support keywords written in typescript ([f13a09a](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/f13a09a85b7e95e824b523764e8f49c1dae6fa0b))
* use draft-06, remove v5 option and tests ([5a63420](https://github.com/ContinuousSecurityTooling/ajv-cli/commit/5a6342066e37b1c967873fb2fd4798853c4e3b56))



