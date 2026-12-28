## [10.1.0](https://github.com/Basis-Theory/java-sdk/compare/10.0.0...10.1.0) (2026-12-28)


### Features

* **ENG-15434:** add IP allowlists for Proxies and Applications in Java SDK ([#152](https://github.com/Basis-Theory/java-sdk/issues/152)) ([12c7161](https://github.com/Basis-Theory/java-sdk/commit/12c7161987d5256fe45409f6a4eb07a199549527))


## [10.0.0](https://github.com/Basis-Theory/java-sdk/compare/9.2.0...10.0.0) (2026-12-16)


### ⚠ BREAKING CHANGES

* **ENG-15070:** the four Apple Pay and Google Pay merchant and certificate delete methods now return
the deleted ApplePayMerchant, ApplePayMerchantCertificates, GooglePayMerchant or
GooglePayMerchantCertificates instead of void, and applePay.session.create now
returns Map<String, Object> instead of String.

### Features

* **ENG-15070:** fix Apple Pay and Google Pay response mismatches ([#151](https://github.com/Basis-Theory/java-sdk/issues/151)) ([f54907b](https://github.com/Basis-Theory/java-sdk/commit/f54907b30d47d633f3a8f660fd2abfad55569723))


## [9.2.0](https://github.com/Basis-Theory/java-sdk/compare/9.1.1...9.2.0) (2026-12-08)


### Features

* **ENG-15089:** expose decryption_failed on token extras in Java SDK ([#150](https://github.com/Basis-Theory/java-sdk/issues/150)) ([e4f275e](https://github.com/Basis-Theory/java-sdk/commit/e4f275effa42a36aebe4b9d314e0c46b9b7afc72))


### [9.1.1](https://github.com/Basis-Theory/java-sdk/compare/9.1.0...9.1.1) (2026-11-19)


### Bug Fixes

* **ENG-13022:** type network token delete conflicts in Java SDK ([#149](https://github.com/Basis-Theory/java-sdk/issues/149)) ([5b1e9b3](https://github.com/Basis-Theory/java-sdk/commit/5b1e9b3fd04a31aa32d4cae3e0f8aa2df83b5da4))


## [9.1.0](https://github.com/Basis-Theory/java-sdk/compare/9.0.0...9.1.0) (2026-11-17)


### Features

* add runtime.execution_role to Reactors and Proxy code transforms ([#148](https://github.com/Basis-Theory/java-sdk/issues/148)) ([3d7911c](https://github.com/Basis-Theory/java-sdk/commit/3d7911cc32ffcc2efb806a61fa406ec180d0bdba))


## [9.0.0](https://github.com/Basis-Theory/java-sdk/compare/8.5.0...9.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **ENG-14143:** applePay.delete and googlePay.delete now return
ApplePayDeleteResponse and GooglePayDeleteResponse instead of string.

### Features

* **ENG-14143:** return typed objects from applePay.delete and googlePay.delete ([#147](https://github.com/Basis-Theory/java-sdk/issues/147)) ([8174639](https://github.com/Basis-Theory/java-sdk/commit/81746395fb8381a9f629adea194b763726694dee))


## [8.5.0](https://github.com/Basis-Theory/java-sdk/compare/8.4.0...8.5.0) (2026-10-21)


### Features

* **ENG-13226:** expose network token descriptions in Java SDK ([#146](https://github.com/Basis-Theory/java-sdk/issues/146)) ([fdda32a](https://github.com/Basis-Theory/java-sdk/commit/fdda32a1f0478447ef6fe22e62746c70cb4da4df))


## [8.4.0](https://github.com/Basis-Theory/java-sdk/compare/8.3.0...8.4.0) (2026-10-16)


### Features

* add Reactor and Proxy runtime log search ([a337966](https://github.com/Basis-Theory/java-sdk/commit/a337966f4d05e8bc494ecd6dd6541d01918a4fad))


## [8.3.0](https://github.com/Basis-Theory/java-sdk/compare/8.2.0...8.3.0) (2026-10-01)


### Features

* add Events listing with cursor pagination ([1347b03](https://github.com/Basis-Theory/java-sdk/commit/1347b03f1ca8834724257856dad77d1a4ae1a9f0))


## [8.2.0](https://github.com/Basis-Theory/java-sdk/compare/8.1.0...8.2.0) (2026-09-16)


### Features

* add proxy hostname transfer, runtime log options, and account updater merchant header ([139dd0e](https://github.com/Basis-Theory/java-sdk/commit/139dd0e28d2d4b7c385332dd331aec34fdb9f201))


## [8.1.0](https://github.com/Basis-Theory/java-sdk/compare/8.0.0...8.1.0) (2026-09-11)


### Features

* **ENG-11715:** resolve US and EU environments to regional hosts ([#141](https://github.com/Basis-Theory/java-sdk/issues/141)) ([46281a0](https://github.com/Basis-Theory/java-sdk/commit/46281a0baa9e397081ba55d59e01ec84c000e93d))


### Tests

* **ENG-11715:** point webhook lifecycle test at a host we own ([#140](https://github.com/Basis-Theory/java-sdk/issues/140)) ([87c3342](https://github.com/Basis-Theory/java-sdk/commit/87c33420d9a6f0ffe12729614a2e0b62a9f7472e))


## [8.0.0](https://github.com/Basis-Theory/java-sdk/compare/7.0.3...8.0.0) (2026-07-15)


### ⚠ BREAKING CHANGES

* Reactor request and response models now use ReactorRuntime instead of Runtime for runtime configuration.

### Features

* add async Reactor SDK contract ([7a6e351](https://github.com/Basis-Theory/java-sdk/commit/7a6e351ac43c5acbb9b013494d0ed7935c105ce2))


### [7.0.3](https://github.com/Basis-Theory/java-sdk/compare/7.0.2...7.0.3) (2026-07-09)


### Bug Fixes

* Publish to Maven Central ([cb0532f](https://github.com/Basis-Theory/java-sdk/commit/cb0532f4d583f407180b90abf2afdd903480bd46))


### [7.0.2](https://github.com/Basis-Theory/java-sdk/compare/7.0.1...7.0.2) (2026-07-06)


### Bug Fixes

* **ENG-11425:** note GH Packages publish uses native GITHUB_TOKEN ([#134](https://github.com/Basis-Theory/java-sdk/issues/134)) ([478e8da](https://github.com/Basis-Theory/java-sdk/commit/478e8daa52381dde37167b349c7a2f8dfe36282a))


## [7.0.0](https://github.com/Basis-Theory/java-sdk/compare/6.1.0...7.0.0) (2026-06-05)


### ⚠ BREAKING CHANGES

* See below.

**1.  — key filter renamed uid=1001(runner) gid=1001(runner) groups=1001(runner),4(adm),100(users),118(docker),999(systemd-journal) → **
The query parameter used to filter by application-key id was renamed to avoid colliding with the path uid=1001(runner) gid=1001(runner) groups=1001(runner),4(adm),100(users),118(docker),999(systemd-journal). Update the request builder:

The getter changed correspondingly ( → ).

**2.  — now returns **
The  success response no longer returns a body. Remove any code reading the old  return value.


**3.  — now paginated**
The return type changed from  to . Iterate the pager instead of reading the list off a wrapper object:


**4.  — method renamed**
Renamed from the auto-derived  to ; the request type was likewise renamed  → .


**5. Tenant owner transfer — moved and renamed**
The transfer-owner call moved off  and onto the  sub-resource, and it now accepts an idempotency key.


**6. Pagination class constructors gained an  parameter**
, , and both  constructors now take an extra  argument (inserted before the supplier). These types are created internally and returned from / methods, so **idiomatic consumers are not affected** — iteration (, , , ) is unchanged, and the generic arity is unchanged ( is still single-arg, so explicit type annotations still compile). This break only reaches code that constructs or subclasses a page type by hand, which is not an expected usage. A new additive  accessor exposes pagination metadata / cursor tokens.

### Behavioral changes (no code change required)

- **Retry timing now honors server hints.** Retries read the  and  response headers, apply ±20% jitter, and cap backoff at 60s, replacing the old fixed exponential backoff. The default  is unchanged (2). You'll see different retry *timing*, and retried requests respect server-specified delays.
- **** now serializes the body via the object mapper instead of emitting the raw object — different  output.  and  accessors are unchanged.
- **Error-body parsing hardened** — unmapped error responses parse through a dedicated path and an empty response body no longer NPEs.
- **Webhook / WebhookList builders are now null-tolerant** —  /  /  no longer throw on .
- **A logging interceptor is always installed but silent by default** — no output unless you opt in via .

### Features

* Major Updates ([add87eb](https://github.com/Basis-Theory/java-sdk/commit/add87eb9d1a1dade1e46f4b3a0d98e8d43d87fc0))


### Tests

* ensure canary tests clean up created resources on failure ([#128](https://github.com/Basis-Theory/java-sdk/issues/128)) ([3e4ff0c](https://github.com/Basis-Theory/java-sdk/commit/3e4ff0c4294226c2a7bcac13ba2cd46eb6d6ed2e))


## [6.1.0](https://github.com/Basis-Theory/java-sdk/compare/6.0.0...6.1.0) (2026-06-01)


### Features

* Add network token account endpoint ([109b2f4](https://github.com/Basis-Theory/java-sdk/commit/109b2f40adb185e327d4e963216799e265691da1))


## [6.0.0](https://github.com/Basis-Theory/java-sdk/compare/5.8.0...6.0.0) (2026-05-20)


### ⚠ BREAKING CHANGES

* Regenerated SDK types for token intent create after data became optional and encrypted was added as an alternative payload field.

### Features

* update Vault API spec ([cc57b56](https://github.com/Basis-Theory/java-sdk/commit/cc57b5637413352cfe43dab15a75a9a1bc4976c6))


## [5.8.0](https://github.com/Basis-Theory/java-sdk/compare/5.7.0...5.8.0) (2026-05-15)


### Features

* **SDK:** remove additionalProperties on AgenticCard ([0d75410](https://github.com/Basis-Theory/java-sdk/commit/0d754104aeba6f5af7103ba6749d34f1d0cf4fba))


## [5.7.0](https://github.com/Basis-Theory/java-sdk/compare/5.6.0...5.7.0) (2026-05-15)


### Features

* **SDK:** update accountUpdatedJob request ([8180547](https://github.com/Basis-Theory/java-sdk/commit/8180547ee01c1475b1e73b1becbf079d643cd1f6))


## [5.6.0](https://github.com/Basis-Theory/java-sdk/compare/5.5.0...5.6.0) (2026-05-06)


### Features

* **SDK:** update accountUpdatedJob Schema ([#118](https://github.com/Basis-Theory/java-sdk/issues/118)) ([abcfaec](https://github.com/Basis-Theory/java-sdk/commit/abcfaec4c760734995e15e6873429ba7e234dea0))


## [5.5.0](https://github.com/Basis-Theory/java-sdk/compare/5.4.0...5.5.0) (2026-04-08)


### Features

* Add Agentic ([#114](https://github.com/Basis-Theory/java-sdk/issues/114)) ([f0e91f3](https://github.com/Basis-Theory/java-sdk/commit/f0e91f35f0f2481fe62d83efaf6d01abcfc6c158))


## [5.4.0](https://github.com/Basis-Theory/java-sdk/compare/5.3.0...5.4.0) (2026-03-31)


### Features

* Add metatdata to 3DS authenticate session ([f499559](https://github.com/Basis-Theory/java-sdk/commit/f49955947e29c4bd53c683118f24a315394dff88))


## [5.3.0](https://github.com/Basis-Theory/java-sdk/compare/5.2.0...5.3.0) (2026-02-24)


### Features

* Updating API contracts ([#95](https://github.com/Basis-Theory/java-sdk/issues/95)) ([c839e8c](https://github.com/Basis-Theory/java-sdk/commit/c839e8cf51bde3a74a601e466b1812e9b0e522ca))


## [5.2.0](https://github.com/Basis-Theory/java-sdk/compare/5.1.0...5.2.0) (2026-02-04)


### Features

* Adding metadata attribute to 3DS ([#93](https://github.com/Basis-Theory/java-sdk/issues/93)) ([d1b5a6b](https://github.com/Basis-Theory/java-sdk/commit/d1b5a6b61684eb2811423617b8ffd43681d40d67))


## [5.1.0](https://github.com/Basis-Theory/java-sdk/compare/5.0.0...5.1.0) (2026-01-27)


### Features

* add disable_detokenization to proxy configuration  ([6e08dc2](https://github.com/Basis-Theory/java-sdk/commit/6e08dc259d266bb10786ef846a59973d0af999e8))


## [5.0.0](https://github.com/Basis-Theory/java-sdk/compare/4.2.0...5.0.0) (2026-01-22)


### ⚠ BREAKING CHANGES

* This version removes the existing Reactors Request objects for Reactors and Reactors Async, allowing the use of dynamic objects

### Features

* Updating Reactor Request objects ([c2a02b4](https://github.com/Basis-Theory/java-sdk/commit/c2a02b4c6113205f1254f916b0b98c5dbcaf45fa))


## [4.2.0](https://github.com/Basis-Theory/java-sdk/compare/4.1.0...4.2.0) (2025-12-09)


### Features

* Change Reactor Runtime to object ([350d9c9](https://github.com/Basis-Theory/java-sdk/commit/350d9c935ac9a993c736a88cc724b12fabd9c1a2))


## [4.1.0](https://github.com/Basis-Theory/java-sdk/compare/4.0.0...4.1.0) (2025-12-02)


### Features

* supporting new environments ([c89d349](https://github.com/Basis-Theory/java-sdk/commit/c89d34972afc037871ca2dd7ada8845efa69b9f5))


## [4.0.0](https://github.com/Basis-Theory/java-sdk/compare/3.1.0...4.0.0) (2025-10-30)


### ⚠ BREAKING CHANGES

* The get tokens v1 endpoint was removed, and the properties ofthe  keys endpoint were renamed

### Features

* renaming keys endpoint properties, and removing get tokens v1 ([#78](https://github.com/Basis-Theory/java-sdk/issues/78)) ([837f346](https://github.com/Basis-Theory/java-sdk/commit/837f3467d4f24d9599298271c63db3c4aa233e94))


## [3.1.0](https://github.com/Basis-Theory/java-sdk/compare/3.0.0...3.1.0) (2025-08-22)


### Features

* Add DELETE endpoint for ApplePay ([6a5b5e2](https://github.com/Basis-Theory/java-sdk/commit/6a5b5e2d0e1a22a62bf439db60ed9d707e8dae0d))


## [3.0.0](https://github.com/Basis-Theory/java-sdk/compare/2.3.1...3.0.0) (2025-08-14)


### ⚠ BREAKING CHANGES

* Deprecating old Google Pay and Apple Pay endpoints

### Features

* Add Google Pay endpoints ([b090131](https://github.com/Basis-Theory/java-sdk/commit/b0901314638c5015a160aaddc727b49a89df9f5a))


### [2.3.1](https://github.com/Basis-Theory/java-sdk/compare/2.3.0...2.3.1) (2025-07-29)


### Bug Fixes

* javadoc publishing error ([6a82133](https://github.com/Basis-Theory/java-sdk/commit/6a82133cd558cd379df71105c3d67b9f2dae2e4e))


## [2.2.0](https://github.com/Basis-Theory/java-sdk/compare/2.1.0...2.2.0) (2025-07-22)


### Features

* Add documents ([#69](https://github.com/Basis-Theory/java-sdk/issues/69)) ([ed4908f](https://github.com/Basis-Theory/java-sdk/commit/ed4908f275536c492da1ab79a7000296b848d0ae))


## [2.1.0](https://github.com/Basis-Theory/java-sdk/compare/2.0.0...2.1.0) (2025-06-04)


### Features

* Add Apple Pay unlink support ([ef140f5](https://github.com/Basis-Theory/java-sdk/commit/ef140f5d744a6c676ea3daede2d1dc6af727c5b1))


## [2.0.0](https://github.com/Basis-Theory/java-sdk/compare/1.6.0...2.0.0) (2025-05-20)


### ⚠ BREAKING CHANGES

* The old methods for using Apple Pay and Token Intents have moved to the connection namespace.

### Features

* Add Apple Pay Token support ([1646589](https://github.com/Basis-Theory/java-sdk/commit/16465892c39f193d8703ccdd0340f0e862f53913))


### Tests

* **eng-8307:** add life cycle test for client encryption keys ([#57](https://github.com/Basis-Theory/java-sdk/issues/57)) ([271481b](https://github.com/Basis-Theory/java-sdk/commit/271481b4d82a3d235d717704f1b7e8708226ece3))


## [1.6.0](https://github.com/Basis-Theory/java-sdk/compare/1.5.0...1.6.0) (2025-05-07)


### Features

* add network tokens and 3ds co-badged cards props ([7b190ef](https://github.com/Basis-Theory/java-sdk/commit/7b190eff5c86336dd69170d85f6450e3cbf9a299))


## [1.5.0](https://github.com/Basis-Theory/java-sdk/compare/1.4.0...1.5.0) (2025-05-05)


### Features

* adds account updater endpoints ([#52](https://github.com/Basis-Theory/java-sdk/issues/52)) ([379f496](https://github.com/Basis-Theory/java-sdk/commit/379f49650135e349d4b0a4744bc6362797434c47))


## [1.4.0](https://github.com/Basis-Theory/java-sdk/compare/1.3.0...1.4.0) (2025-04-29)


### Features

* Add card fields to tokens and token-intents ([#51](https://github.com/Basis-Theory/java-sdk/issues/51)) ([1a423c2](https://github.com/Basis-Theory/java-sdk/commit/1a423c28cde0df03a80738771d3ef2c92b4000ef))


## [1.3.0](https://github.com/Basis-Theory/java-sdk/compare/1.2.0...1.3.0) (2025-04-01)


### Features

* Add registerAll to Apple Pay Domains and network token create ([9dac1f2](https://github.com/Basis-Theory/java-sdk/commit/9dac1f22709122da5c7ea5cf3c9529cd90db1c2f))


## [1.2.0](https://github.com/Basis-Theory/java-sdk/compare/1.1.0...1.2.0) (2025-03-31)


### Features

* Add support for response headers ([3c5edb6](https://github.com/Basis-Theory/java-sdk/commit/3c5edb60df4272a9d6b0ba40c221b3c22dff6698))


## [1.1.0](https://github.com/Basis-Theory/java-sdk/compare/1.0.1...1.1.0) (2025-03-18)


### Features

* Apple Pay support ([28157ab](https://github.com/Basis-Theory/java-sdk/commit/28157abb2b4ce43748d0cbf0cbb240a8df2ead6a))


### [1.0.1](https://github.com/Basis-Theory/java-sdk/compare/1.0.0...1.0.1) (2025-03-18)


### Bug Fixes

* Fix tests ([#37](https://github.com/Basis-Theory/java-sdk/issues/37)) ([a0b8915](https://github.com/Basis-Theory/java-sdk/commit/a0b891505893dcb204547efa068da5ed14061926))


## [1.0.0](https://github.com/Basis-Theory/java-sdk/compare/0.3.1...1.0.0) (2025-03-05)


### ⚠ BREAKING CHANGES

* Updated Token Usage response and removes expires_at from Applications

### Features

* adding get token intents ([f108c92](https://github.com/Basis-Theory/java-sdk/commit/f108c928d8ec94a00be0b1a8629679f238d70674))


### [0.3.1](https://github.com/Basis-Theory/java-sdk/compare/0.3.0...0.3.1) (2025-01-31)


### Bug Fixes

* Add  to token intents ([4206620](https://github.com/Basis-Theory/java-sdk/commit/4206620a3f1de8cd09943370346154eb2e59c37e))


## [0.3.0](https://github.com/Basis-Theory/java-sdk/compare/0.2.0...0.3.0) (2025-01-30)


### Features

* Add Google Pay tokenization ([6b93d02](https://github.com/Basis-Theory/java-sdk/commit/6b93d02be691ec282584945fd88e413753a5cb51))


## [0.2.0](https://github.com/Basis-Theory/java-sdk/compare/0.1.4...0.2.0) (2025-01-27)


### Features

* Google Pay ([41ca83c](https://github.com/Basis-Theory/java-sdk/commit/41ca83c8e59bc85c9e679f257d7515be59dd00cc))


### [0.1.4](https://github.com/Basis-Theory/java-sdk/compare/0.1.3...0.1.4) (2024-12-11)


### Bug Fixes

* Support PATCH operations ([#28](https://github.com/Basis-Theory/java-sdk/issues/28)) ([4925845](https://github.com/Basis-Theory/java-sdk/commit/4925845191d9dd8fc4c215f3b5265ee4632d0c97))


### [0.1.3](https://github.com/Basis-Theory/java-sdk/compare/0.1.2...0.1.3) (2024-12-11)


### Bug Fixes

* package name prefix ([#27](https://github.com/Basis-Theory/java-sdk/issues/27)) ([39f8c01](https://github.com/Basis-Theory/java-sdk/commit/39f8c016b46e092cb94dc62a1dd5a6b0490182ed))


### Continuous Integration

* update release notifications ([#26](https://github.com/Basis-Theory/java-sdk/issues/26)) ([fac1f57](https://github.com/Basis-Theory/java-sdk/commit/fac1f574ad1fccad029606dbf4d481ff3a5a7b96))


### [0.1.2](https://github.com/Basis-Theory/java-sdk/compare/0.1.1...0.1.2) (2024-11-20)


### Bug Fixes

* Add token-intents ([#25](https://github.com/Basis-Theory/java-sdk/issues/25)) ([248128c](https://github.com/Basis-Theory/java-sdk/commit/248128cbe0fec88dffd86b736f15af589b214718))


### [0.1.1](https://github.com/Basis-Theory/java-sdk/compare/0.1.0...0.1.1) (2024-11-20)


### Bug Fixes

* Update to latest specs ([#24](https://github.com/Basis-Theory/java-sdk/issues/24)) ([a85aea3](https://github.com/Basis-Theory/java-sdk/commit/a85aea345c3b181365581977e1963b8c226ee28f))


## [0.1.0](https://github.com/Basis-Theory/java-sdk/compare/0.0.5...0.1.0) (2024-11-15)


### Features

* Add correlation id ([#23](https://github.com/Basis-Theory/java-sdk/issues/23)) ([50f8e4e](https://github.com/Basis-Theory/java-sdk/commit/50f8e4ef867d750851402531bc88ff237220b78b))


### [0.0.5](https://github.com/Basis-Theory/java-sdk/compare/0.0.4...0.0.5) (2024-11-05)


### Bug Fixes

* Renames 3DS, Enrichments, and Tenant Owner methods ([#18](https://github.com/Basis-Theory/java-sdk/issues/18)) ([88b9470](https://github.com/Basis-Theory/java-sdk/commit/88b947027ce651ddd4807ea4ace9064726d6aae3))


### [0.0.4](https://github.com/Basis-Theory/java-sdk/compare/0.0.3...0.0.4) (2024-11-05)


### Bug Fixes

* Add empty Changelog ([#16](https://github.com/Basis-Theory/java-sdk/issues/16)) ([101755b](https://github.com/Basis-Theory/java-sdk/commit/101755be3193c18b8e000c1dd6e171147e3e61d6))


