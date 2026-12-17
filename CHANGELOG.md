# Changelog

## [0.31.0](https://github.com/kernel/hypeman-ts/compare/v0.30.0...v0.31.0) (2026-12-17)


### Features

* Import Firecracker standby instances from trusted peers ([237c9e8](https://github.com/kernel/hypeman-ts/commit/237c9e88f4362484f2a7564da3246f96c151cbe9))

## [0.30.0](https://github.com/kernel/hypeman-ts/compare/v0.29.0...v0.30.0) (2026-11-30)


### Features

* Add force option to instance stop ([7407da4](https://github.com/kernel/hypeman-ts/commit/7407da4fcd7fe38763ce44aa16a5efdb3f70b4bf))
* Allow updating instance network bandwidth after creation ([e2d3409](https://github.com/kernel/hypeman-ts/commit/e2d3409ac490cdb22136108e0522507d00b1a811))
* Support per-build registry credentials ([7472b60](https://github.com/kernel/hypeman-ts/commit/7472b604ba98707d81d41d02f493db46e6f66e7d))

## [0.29.0](https://github.com/kernel/hypeman-ts/compare/v0.28.0...v0.29.0) (2026-11-09)


### Features

* Add Windows hypervisor primitives ([a0b69e9](https://github.com/kernel/hypeman-ts/commit/a0b69e995022e8f39d2df180f7b71cdd9dc5231d))
* Integrate vendor VFIO vGPUs into the instance lifecycle ([2222034](https://github.com/kernel/hypeman-ts/commit/2222034d8980f9052f1b29774d3417bcbce8b05b))
* Place vGPU profiles the driver hides from creatable lists ([e7f429c](https://github.com/kernel/hypeman-ts/commit/e7f429c3dcf2021f62ee13ef5f036da064d668d3))
* Update Hypeman build toolchains to Go 1.26.10 ([26e9bdb](https://github.com/kernel/hypeman-ts/commit/26e9bdb59bd86802771ffde0289e2f96b0ffebc4))

## [0.28.0](https://github.com/kernel/hypeman-ts/compare/v0.27.0...v0.28.0) (2026-09-01)


### Features

* Add local image tagging on shared content storage ([7145288](https://github.com/kernel/hypeman-ts/commit/7145288a7156878f4f1d74c983fb74284f468e40))

## [0.27.0](https://github.com/kernel/hypeman-ts/compare/v0.8.0...v0.27.0) (2026-08-31)


### Features

* Allow skipping graceful shutdown on instance delete ([4cd1153](https://github.com/kernel/hypeman-ts/commit/4cd115310104722fe9ce8ab2b307d535c16d25dd))


### Chores

* align release version ([59d7dc7](https://github.com/kernel/hypeman-ts/commit/59d7dc750c194dc450922e97f8c6231bf1c73742))

## [0.8.0](https://github.com/kernel/hypeman-ts/compare/v0.7.0...v0.8.0) (2026-08-21)


### Features

* Repair SDK tracking generation ([a6716d0](https://github.com/kernel/hypeman-ts/commit/a6716d0c0b912758dd05cdafa826b9ba35657aca))

## [0.7.0](https://github.com/kernel/hypeman-ts/compare/v0.6.0...v0.7.0) (2026-08-17)


### Features

* add Python SDK WebSocket primitives ([b038e6f](https://github.com/kernel/hypeman-ts/commit/b038e6f5153fb7311cbefe74d7630ac81f19f12c))
* Point at pending stlc seal-tracking PRs ([9145d06](https://github.com/kernel/hypeman-ts/commit/9145d064670b4eb38fea6f4bf0f5c9f3b46653d2))

## [0.6.0](https://github.com/kernel/hypeman-ts/compare/v0.5.1...v0.6.0) (2026-08-12)


### Features

* Add QEMU microvm hypervisor backend ([f8c18cf](https://github.com/kernel/hypeman-ts/commit/f8c18cf81953831bf2464f08c9e19a918ffdfb0c))
* Add request header authorization to ingress rules ([2fb6855](https://github.com/kernel/hypeman-ts/commit/2fb68550870bace083b8636cc32e5d92255e527b))
* chore(stlc): seal custom-code tracking files ([fd74279](https://github.com/kernel/hypeman-ts/commit/fd74279abdea5b466a4c5b031150aba1b0d0cdc0))

## 0.5.1 (2026-08-06)

Full Changelog: [v0.5.0...v0.5.1](https://github.com/kernel/hypeman-ts/compare/v0.5.0...v0.5.1)

## 0.5.0 (2026-07-29)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/kernel/hypeman-ts/compare/v0.4.0...v0.5.0)

### Features

* Add design proposal: Rosetta x86-64 emulation for vz Linux guests ([4ed6797](https://github.com/kernel/hypeman-ts/commit/4ed67979a2ec71e383a4b57c8c25dab014e3b1fa))
* Add instance health checks ([a14bf8c](https://github.com/kernel/hypeman-ts/commit/a14bf8c33cbb1da1b31985ae07287741dd03fd7c))
* Add instance restart policy ([adb5d8c](https://github.com/kernel/hypeman-ts/commit/adb5d8c01a4fc8a651846220783a2d18cfab155b))
* Add POST /instances/{id}/auto-standby/reset ([588987e](https://github.com/kernel/hypeman-ts/commit/588987e7671660512f4ce9662952d7b7d568680f))
* Make an auto-standby hold replace the previous deadline ([4c90b67](https://github.com/kernel/hypeman-ts/commit/4c90b67f2dfb826f6c33421124d3f9aac2fd8b6c))
* Model template as an instance state instead of a separate registry ([09a28d5](https://github.com/kernel/hypeman-ts/commit/09a28d5ec8879ae327779f36731634f21a9d2f23))
* Revert template state model ([549ddec](https://github.com/kernel/hypeman-ts/commit/549ddec949eaba175f8e4c7815cc746c7df07d0d))
* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([ffbb89c](https://github.com/kernel/hypeman-ts/commit/ffbb89c12646f69d6ceaaf30b0cbb5cb76609f10))
* support setting headers via env ([8c41637](https://github.com/kernel/hypeman-ts/commit/8c41637dbd676b249430413051bdadfe92201a60))
* Track per-phase duration on each instance ([8da2e87](https://github.com/kernel/hypeman-ts/commit/8da2e876d19cd768aa959b86fcbfd052e926acd4))


### Bug Fixes

* **ci:** bump @arethetypeswrong/cli to ^0.18.0 and run CI workflows on Node 24 ([4db99ac](https://github.com/kernel/hypeman-ts/commit/4db99acc7c4cf0fa1e8a303d663d89ac060d9de1))
* **client:** send content-type header for requests with an omitted optional body ([0b1bd07](https://github.com/kernel/hypeman-ts/commit/0b1bd07d39c4c8f0b199bb175222e124467ca3ef))
* remove incorrect setup-bun input — project uses pnpm ([2c9abc9](https://github.com/kernel/hypeman-ts/commit/2c9abc9e051679ae26fbac542a517ac850478f55))
* **typescript:** upgrade tsc-multi so that it works with Node 26 ([c543e44](https://github.com/kernel/hypeman-ts/commit/c543e4487ce62b3f2f8d2d7efe1b3f11d9b4908d))


### Chores

* **format:** run eslint and prettier separately ([035aa83](https://github.com/kernel/hypeman-ts/commit/035aa836b91de2a9cecadd9fafa1e4e23da3332d))
* **internal:** codegen related update ([c8083ea](https://github.com/kernel/hypeman-ts/commit/c8083eae34e271fdb6f3d50e75d4a2069d26565b))
* **internal:** more robust bootstrap script ([a369af6](https://github.com/kernel/hypeman-ts/commit/a369af6d536e7ba7baf93220e94e4d3183a48899))
* redact api-key headers in debug logs ([a985151](https://github.com/kernel/hypeman-ts/commit/a985151f67754cc519c31a24382c299a373d193b))
* **tests:** remove redundant File import ([85aa1c8](https://github.com/kernel/hypeman-ts/commit/85aa1c842515acb545294eda5626538aee5c27d4))

## 0.4.0 (2026-04-17)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/kernel/hypeman-ts/compare/v0.3.0...v0.4.0)

### Features

* Add standby compression start delay ([17ba616](https://github.com/kernel/hypeman-ts/commit/17ba61619c5c6d8112c06cc371d54f6206d1b650))


### Chores

* **internal:** codegen related update ([335e04d](https://github.com/kernel/hypeman-ts/commit/335e04dd5938e5b26b47a8f55bf7311661a0d9a5))

## 0.3.0 (2026-04-07)

Full Changelog: [v0.2.2...v0.3.0](https://github.com/kernel/hypeman-ts/compare/v0.2.2...v0.3.0)

### Features

* Add Linux auto-standby controller and E2E coverage ([ebdbe6e](https://github.com/kernel/hypeman-ts/commit/ebdbe6ed58801ccd8e9a4324aaf7eb1e0a9abe8e))


### Bug Fixes

* **internal:** gitignore generated `oidc` dir ([c734bc1](https://github.com/kernel/hypeman-ts/commit/c734bc160d0d464b7a54b54b96d4e14a8c587c00))

## 0.2.2 (2026-03-28)

Full Changelog: [v0.2.1...v0.2.2](https://github.com/kernel/hypeman-ts/compare/v0.2.1...v0.2.2)

## 0.2.1 (2026-03-28)

Full Changelog: [v0.2.0...v0.2.1](https://github.com/kernel/hypeman-ts/compare/v0.2.0...v0.2.1)

### Features

* Use OIDC for Stainless npm publishing ([31bca82](https://github.com/kernel/hypeman-ts/commit/31bca82b2de443407301f6944b8cd2cc8a6633d6))

## 0.2.0 (2026-03-28)

Full Changelog: [v0.1.0...v0.2.0](https://github.com/kernel/hypeman-ts/compare/v0.1.0...v0.2.0)

### Features

* add active ballooning reclaim controller ([d5dc028](https://github.com/kernel/hypeman-ts/commit/d5dc0286ee9626e5881a550cf74bd569416f65c2))
* Add always-on /metrics endpoint with dual pull/push telemetry ([41556a9](https://github.com/kernel/hypeman-ts/commit/41556a922b51d2de413fd4486e86a2ff107cdd48))
* add boot time optimizations for faster VM startup ([20a98ea](https://github.com/kernel/hypeman-ts/commit/20a98ea15491dc399f57ea5cc5d10f2549d1c4bd))
* Add cloud hypervisor VM forking helpers ([2bdda88](https://github.com/kernel/hypeman-ts/commit/2bdda88d46adce289f72f5f18eb5f1329651cd33))
* add Firecracker hypervisor support ([cb6868a](https://github.com/kernel/hypeman-ts/commit/cb6868a04419ca033fe96515928147ef88dde0dd))
* Add fork operation to stainless config ([051910e](https://github.com/kernel/hypeman-ts/commit/051910e5467911261afc3961bcdeb817f473cd17))
* Add image_name parameter to builds ([53f6062](https://github.com/kernel/hypeman-ts/commit/53f60623433c9eead1742967fcd31644e4b0c2fe))
* add metadata and state filtering to GET /instances ([a242835](https://github.com/kernel/hypeman-ts/commit/a242835a76f4fcdc6e2bba1d6d2190831f5f90c0))
* Add metadata field to instances ([705fa54](https://github.com/kernel/hypeman-ts/commit/705fa54813ccae1f18473ba4b30c27b0646519ca))
* Add optional snapshot compression defaults and standby integration ([1733abb](https://github.com/kernel/hypeman-ts/commit/1733abbd763aaea69a3c1e418e9edd64f895d71f))
* add optional VM egress MITM proxy with mock-secret header rewriting ([99c8182](https://github.com/kernel/hypeman-ts/commit/99c818225c466f8ca53ceb64f11a4c631082e2a9))
* Add scheduled instance snapshots with retention cleanup ([c753e7d](https://github.com/kernel/hypeman-ts/commit/c753e7d8db7c6f364915240fec01ca32e808d26a))
* Add strict metadata tags across mutable resources ([968bb7c](https://github.com/kernel/hypeman-ts/commit/968bb7c4dc2843612c943024033fbfd32f4ea771))
* Add to stainless config new API endpoints ([72cbe88](https://github.com/kernel/hypeman-ts/commit/72cbe8848676023c5cc9c270d5936c37ddf3e3f3))
* Add vGPU support ([4eade24](https://github.com/kernel/hypeman-ts/commit/4eade24f03d1e9ef5d62757ae8a9bc3a0f446f13))
* Add waitForState endpoint for blocking state transitions ([8480bcf](https://github.com/kernel/hypeman-ts/commit/8480bcf5d69de2b0ec82891c57386fddd049f497))
* **api:** manual updates ([5534841](https://github.com/kernel/hypeman-ts/commit/5534841c1706682c4a75e502afafb3f1f399069c))
* Better stop behavior ([9f37284](https://github.com/kernel/hypeman-ts/commit/9f372846f08ec591342f525498449861990821c5))
* **builds:** implement two-tier build cache with per-repo token scopes ([53c9b24](https://github.com/kernel/hypeman-ts/commit/53c9b248c245c1cb5f1e0dae46a1448de430c283))
* Disable default hotplug memory allocation ([faf4dc6](https://github.com/kernel/hypeman-ts/commit/faf4dc61986551605bed903ed26a12a8a6991b6c))
* Rename tag fields from metadata to tags ([e2ce0c6](https://github.com/kernel/hypeman-ts/commit/e2ce0c62c14252dcb12c81a4dec69a7a247b6dc6))
* Resource accounting ([57ff511](https://github.com/kernel/hypeman-ts/commit/57ff511aa73bbc08b67496d7b807418b9342dc87))
* Snapshot ([ecb2c76](https://github.com/kernel/hypeman-ts/commit/ecb2c7652e4180b6bbb87c2f564ba7759c1c792b))
* support updating egress proxy secret envs for key rotation ([f5bc12b](https://github.com/kernel/hypeman-ts/commit/f5bc12b81b0bda445d8feab08f665d1b6438b1f9))
* Use resources module for input validation ([8dc08a4](https://github.com/kernel/hypeman-ts/commit/8dc08a468794e1fead711c5c1b538d02cd7f49c9))
* wire up memory_mb and cpus in builds API ([2622949](https://github.com/kernel/hypeman-ts/commit/262294908012266f80a4ac22e90bd716f140bf4a))


### Bug Fixes

* **client:** avoid memory leak with abort signals ([c7d1058](https://github.com/kernel/hypeman-ts/commit/c7d1058f991d4282d2992491c5858c296530b34d))
* **client:** avoid removing abort listener too early ([cac5859](https://github.com/kernel/hypeman-ts/commit/cac585933f34e0cad58e6d6b423f7f611f1dddb9))
* **client:** preserve URL params already embedded in path ([5672cd5](https://github.com/kernel/hypeman-ts/commit/5672cd55c2badc43bb64560460bb8ade4388f222))
* **docs/contributing:** correct pnpm link command ([9ead7e9](https://github.com/kernel/hypeman-ts/commit/9ead7e98cc683f1f74d62943e0e5a134ecba19f5))


### Chores

* break long lines in snippets into multiline ([48ae7b9](https://github.com/kernel/hypeman-ts/commit/48ae7b93d321533d96fc9e5be246450fb93eb725))
* **ci:** skip lint on metadata-only changes ([59a02df](https://github.com/kernel/hypeman-ts/commit/59a02dff62de2763cc82c69f5d166ef50cae1977))
* **ci:** skip uploading artifacts on stainless-internal branches ([0c2aa7b](https://github.com/kernel/hypeman-ts/commit/0c2aa7b581f7f994a194ed6d213ac14c61067186))
* **ci:** upgrade `actions/github-script` ([46d5e26](https://github.com/kernel/hypeman-ts/commit/46d5e26a7c2d5f53b4a9d88558d0f96561cf1b7d))
* **client:** do not parse responses with empty content-length ([e1a8e7d](https://github.com/kernel/hypeman-ts/commit/e1a8e7ddce0e0b78639288823d893440dc01262e))
* **client:** restructure abort controller binding ([c340384](https://github.com/kernel/hypeman-ts/commit/c34038491bbad4e864a82aec0a21673cbad5e614))
* **internal/client:** fix form-urlencoded requests ([71179bd](https://github.com/kernel/hypeman-ts/commit/71179bd2f8052d73b16906ed61a94f72c9c3355c))
* **internal:** avoid type checking errors with ts-reset ([4111306](https://github.com/kernel/hypeman-ts/commit/411130694b4769df7881b902ed70500bdccf4022))
* **internal:** codegen related update ([b66ff6c](https://github.com/kernel/hypeman-ts/commit/b66ff6c6fb7e26284f478d8aa13dd808e998565d))
* **internal:** move stringifyQuery implementation to internal function ([0c0a780](https://github.com/kernel/hypeman-ts/commit/0c0a780fa787b84dd065731bafec44e826677b9f))
* **internal:** remove mock server code ([a1f66de](https://github.com/kernel/hypeman-ts/commit/a1f66deac705256152e54e04dcb389a0be3f18bb))
* **internal:** tweak CI branches ([0955bb8](https://github.com/kernel/hypeman-ts/commit/0955bb8d343f0c20a411c17959950ac275498686))
* **internal:** update `actions/checkout` version ([ba20375](https://github.com/kernel/hypeman-ts/commit/ba2037568735937bda37a9ca386c781eb00e723a))
* **internal:** update dependencies to address dependabot vulnerabilities ([abd4d6d](https://github.com/kernel/hypeman-ts/commit/abd4d6d38b8acf6d153a286242a58661086519b0))
* **internal:** update gitignore ([6cf0c0e](https://github.com/kernel/hypeman-ts/commit/6cf0c0eb832481431a961745aa82b3c3e05f69e5))
* **internal:** update lock file ([8593b7c](https://github.com/kernel/hypeman-ts/commit/8593b7c196af2b6b63121135a5a3dc18edfec04e))
* **internal:** upgrade babel, qs, js-yaml ([cad9e24](https://github.com/kernel/hypeman-ts/commit/cad9e2468b82a08e525c728e61a1e7266e1fc1b7))
* **internal:** upgrade brace-expansion and @babel/helpers ([bef9226](https://github.com/kernel/hypeman-ts/commit/bef9226de43a88d06e8a9688b7701e44c311ebf4))
* **internal:** upgrade pnpm ([1c71418](https://github.com/kernel/hypeman-ts/commit/1c714185893f1a686b2ea003fb4eae636a2fba33))
* **internal:** upgrade pnpm version ([afc35ed](https://github.com/kernel/hypeman-ts/commit/afc35edd4af9a0fe863142f701223e8f3d604d0d))
* **stainless:** update SDKs for PR [#116](https://github.com/kernel/hypeman-ts/issues/116) ([43903dc](https://github.com/kernel/hypeman-ts/commit/43903dc9fb481fc794c1eddbfc74bb89d0bbd474))
* **test:** update skip reason message ([bd159ea](https://github.com/kernel/hypeman-ts/commit/bd159ea40dae40b191dd4f8399466f57dca472ad))
* update mock server docs ([96f81df](https://github.com/kernel/hypeman-ts/commit/96f81dfe6dca9164b6bc3a4c219ac4eab1808fc9))
* update placeholder string ([aacc63d](https://github.com/kernel/hypeman-ts/commit/aacc63d90b58ab4f158960f17a114c3766f54249))
* update SDK settings ([96c209c](https://github.com/kernel/hypeman-ts/commit/96c209cdb9d3b8ef4f86cdae630d1f5a7dc1a273))


### Refactors

* cross-platform foundation for macOS support ([da5e553](https://github.com/kernel/hypeman-ts/commit/da5e5532f852ace9a21fb273fd2d73f8b643db2e))

## 0.1.0 (2025-12-23)

Full Changelog: [v0.0.2...v0.1.0](https://github.com/onkernel/hypeman-ts/compare/v0.0.2...v0.1.0)

### Features

* add cpToInstance and cpFromInstance functions ([113b412](https://github.com/onkernel/hypeman-ts/commit/113b4129c3bcca7f2ba8cc1c590542a00ad873a0))
* add hypeman cp for file copy to/from running VMs ([0ee9f4a](https://github.com/onkernel/hypeman-ts/commit/0ee9f4a86ea8a6a94b896ce66cf7dc90a8d7c296))
* **api:** add autogenerated stat endpoint from Stainless ([38c9dbd](https://github.com/onkernel/hypeman-ts/commit/38c9dbdf9a129b434b7c9246d321da6b6f9ed2d4))
* QEMU support ([8f0f4f4](https://github.com/onkernel/hypeman-ts/commit/8f0f4f4b0cf1723af0cd79e549f4aacaa9c6584b))


### Bug Fixes

* **cp:** address bugbot review comments ([ba6c287](https://github.com/onkernel/hypeman-ts/commit/ba6c2876049bae125951dbe363f5d6deabaaf03f))


### Chores

* sync repo ([75f4200](https://github.com/onkernel/hypeman-ts/commit/75f4200bb4c22d85be3ab8b065078ee1165cfa22))

## 0.0.2 (2025-12-22)

Full Changelog: [v0.0.1...v0.0.2](https://github.com/onkernel/hypeman-ts/compare/v0.0.1...v0.0.2)

### Chores

* configure new SDK language ([9eba465](https://github.com/onkernel/hypeman-ts/commit/9eba465b84418dc70994a43eb6b28e498841d8a6))
* update SDK settings ([8a8e921](https://github.com/onkernel/hypeman-ts/commit/8a8e92120eea2a6cd22182555ec2caa2d159fca0))
* update SDK settings ([523dcfd](https://github.com/onkernel/hypeman-ts/commit/523dcfdff90593e47211b52a05f8d3bed1433780))
