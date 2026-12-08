# Changelog

## [3.1.1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v3.1.0...v3.1.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#156](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/156)) ([92d2100](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/92d2100bc3a2f8a260f2bea86a93495117cdbfb4))
* **deps:** bump the org-actions group with 7 updates ([#157](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/157)) ([d669194](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d66919485e152f7f48f0a5dfae253f277fa007ee))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/375)) ([#152](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/152)) ([6bd48ce](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6bd48ce4e75fe194c7e9bb8bbaa40c83a1833e84))

## [3.1.0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v3.0.0...v3.1.0) (2026-10-21)


### Features

* add optional VNet flow logs with traffic analytics ([#150](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/150)) ([8e1502f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/8e1502f508fb11a376061819e51e953a27f946af))

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v2.0.0...v3.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* requires Terraform >= 1.16.6 and azurerm ~> 5.10. subnets is typed and three subnet defaults change. private_dns_zone_id is removed. nsg_ids and route_tables_ids keys must name a subnet.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#148](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/148)) ([850a927](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/850a927d6eabee955ff8605f2335524c57a4cee5))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v1.1.2...v2.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* consumers on azurerm 4.x or Terraform below 1.16 must upgrade.

### Features

* support azurerm 5.7 and Terraform 1.16 ([#142](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/142)) ([5ff9036](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5ff9036e11f4c598e492b4aefc7e2941bf57cd00))


### Miscellaneous

* **deps:** bump the org-actions group with 7 updates ([#145](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/145)) ([4624e85](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/4624e85c542216be3d1ce3376f5632b3a9c7a885))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v1.1.1...v1.1.2) (2026-10-20)


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([d946a74](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d946a7480da9d4bbadc418e73355c4bcfa1cb2e0))
* **ci:** add org-dependabot-auto-merge caller (v0.11.3) ([#125](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/125)) ([88fbef0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/88fbef0ed84eba6354c03ed9ff4628440ab5ba91))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#123](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/123)) ([93ee4a5](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/93ee4a5111b3698593a08d9a912845e93d6be513))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#137](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/137)) ([5b670e3](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5b670e3d0676c1dc7a3fb291a7d38fb6f1441638))
* **deps:** bump the org-actions group with 7 updates ([#132](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/132)) ([dd2163d](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/dd2163dbf83b0b972c2dddd161381afa6659da09))
* **deps:** bump the org-actions group with 7 updates ([#144](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/144)) ([1c7a5bb](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1c7a5bbfda0c90029628df87400844bf13edc98f))
* **deps:** bump the org-actions group with 8 updates ([#126](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/126)) ([87b402f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/87b402f0ec1d7a9a0e323ad141df05ea376e276b))
* **deps:** bump the org-actions group with 8 updates ([#127](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/127)) ([177a6dc](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/177a6dc13048303dc777422b11b5808cc4297e0a))
* **deps:** bump the org-actions group with 8 updates ([#128](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/128)) ([35d2b0a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/35d2b0a6d1bd1a476fd7dea2eece1f246a2aadee))
* **deps:** bump the org-actions group with 8 updates ([#129](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/129)) ([1e5aab3](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1e5aab32112ee0d26780fbb7b9ced41996cbeaa0))
* **docs:** generate README from _header.md and _footer.md ([#135](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/135)) ([56724f6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/56724f695afcf2af377ae2396fccab83787ece9b))
* refresh PR template ([#134](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/134)) ([c2371ac](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c2371acbbcebb1284620a8c69e1641829c33c2e9))
* retire org-tree-readme ([#130](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/130)) ([3222a5f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/3222a5f8dcea4e433256426d064e7cc124efb8bf))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v1.1.0...v1.1.1) (2026-07-06)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/130)) ([#110](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/110)) ([6d72514](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6d72514952c69132dddb2e8a1d9963afa7102fd8))
* tf validate workflow ([efa1c88](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/efa1c887f7204263531c93f9182da2770ac585ec))
* tf validate workflow ([a6d86d4](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a6d86d443eedc908952ff7b742bb7ead02298b20))
* update license year to 2026 ([#31](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/31)) ([4f40d81](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/4f40d81ec99b194d29387fa60d6a18fd30db995c))
* use correct CoalForge team slug ([bad62ea](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/bad62ea284daf636c37cd11e10abccb821f0797f))


### Miscellaneous

* **deps:** bump actions/create-github-app-token from 2 to 3 ([0302c77](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0302c771fd2f51b855a4ce3e08a1af36821c5597))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([c0e86c8](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c0e86c8a16dbf4bbc893f8ee5d9880adf0f5cb6f))
* **deps:** bump actions/github-script from 8 to 9 ([#103](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/103)) ([72af1dc](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/72af1dc8697bef1d2bb8f8db2ba94c16e789dcac))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([6288b44](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6288b44f797076cdc2a83040395c04225cc5a3d0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([6e6e56f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6e6e56fd013b2f7a65b1502c52cbaa42cfa60e7d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([79bd7b6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/79bd7b654bf9c38ec373a44c55926f630d885d74))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([5f4e0d6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5f4e0d6296a25993867132361106b218e3382ef7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([41d8e66](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/41d8e66477a35aa3b1d531dcbe036a770265dcb5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([f656ff1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/f656ff184f386b498acfdd8ac013bb06f4259286))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([00860f6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/00860f6f0192661d0e87490206c1016513eb2ead))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([d6803d9](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d6803d955d4adc230c58b239dcf35d0ed453c9b7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.0 to 0.1.1 ([9041ce6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9041ce621fe326fa0bff59e5679b1df780aa3599))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.1 to 0.2.1 ([f9a035c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/f9a035c1d0c1e9c5c75c1f7345ccad9b195cf88b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.2 ([cf7a443](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cf7a443bd054630a7b740eb4fd57f708e78c6ab4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.2 to 0.2.4 ([62acc30](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/62acc30f9fb45feb906bce20f200b2e2400dd56d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.1 ([fd578f1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/fd578f198ff625943935bd761f142cd6e4375f9e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([a15befc](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a15befced262716d761b0526e79e8556b1964ccc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.1 ([20f6c1e](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/20f6c1eebb10d8e3dec0f44480b0078b3d7251af))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([a873065](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a8730658f6e2ba5f6926a970528ae745d3503ade))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([f708812](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/f7088123835d46eb5d037b7da0ad6864a10d9f01))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([d5d4438](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d5d4438d24ad172daba3788770f37f365e2a6cc8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([805e1ea](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/805e1ea45d0d2ed87a78c4092ebcb834cd12be25))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([6fbb065](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6fbb065ef5514599332eda6b956407a30e5ae085))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([99fea1a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/99fea1a0fcbff315d960a50f5beeffbb46066911))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([6d8e77a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6d8e77a7be04b6995a4d9fa24df65599d8de1f9c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([4c4aff5](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/4c4aff524034d021a7cc596fb9980b23e532ccb9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.0 to 0.1.1 ([91c89ec](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/91c89ec68f4b133d91f362e73fc886d31cc88a87))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.1 to 0.2.1 ([c897517](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c897517ca23c6677cc42e1b3b5090c79a98dae31))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.4 ([5bc9bfc](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5bc9bfc1b31b457382233de9635b396da62dbcc9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.1 ([506500b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/506500bb8382f210922f2f48d2fd3f34982727f2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([3b1107a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/3b1107ab2ac3de92ae07e83d738650ec16afa8e5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.1 ([c3bec6f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c3bec6f02d7769654b880fc9a57d0eedceb7db44))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([cd35570](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cd35570991472ffd83205951409fb2c88c53b11c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.5.1 to 0.8.2 ([#115](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/115)) ([1a27dc5](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1a27dc506ba66c5f6a2aeec2e5146bf41aa62a42))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.8.2 to 0.10.0 ([#121](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/121)) ([803c074](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/803c0749a86a7241927aae3848cc0de22386f1f5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([7e47eab](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7e47eaba16906c87872a782fb17dabd9d85451e0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([3180dbb](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/3180dbb369f378fed0129fcd2b3820f8b468e12e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([cb2b87e](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cb2b87ea9009efa8255f71a023ea1b0da04cc9ba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([1117e6c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1117e6c789a5300687b4d0943a64fca25dcdeded))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([a1d661a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a1d661ae83c37e8ae538f69e8d146d5b2eee0d54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([a660ac7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a660ac7177a1dcc9305a884a47c51d40bb7a334e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([e08ccf7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/e08ccf70efc8932f0dc055e5cc92e862bf31da4e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#107](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/107)) ([b32334f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/b32334f2de2c18ea631ab3bc73379cd47b8ba1d3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.0 to 0.1.1 ([692fe65](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/692fe655353b033eada0d116c3a212bd4687350b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([289d434](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/289d434e8e9908dfb8ca93d484fe8fa3c6c5c455))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.4 ([748e35b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/748e35bb2211f1bb0424ad50d6b7ed59736986e6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.1 ([ac4eea1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/ac4eea1cbab7c52dab712babf7adc47806b73c42))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([1428a01](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1428a0113b999c2431a2350e8d54c34609a1b7f1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.1 ([a440247](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a44024766bef84fcf357ab56a22e8a74e877b8d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([7fe4ac9](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7fe4ac97dedf27a9d319c38b1435d00cf7955c54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([505f2e6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/505f2e6e0b6e25634a4389e186c1ee6ad416bea8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([35acc8b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/35acc8b2ccc390d1c7f45161f9b067653533edfd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([29c0224](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/29c0224b069b46988cd1ae917c5d593ad3399e62))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([ce8fc8a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/ce8fc8a9a512210db6f4f87626878387c200c870))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([a04a8f7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a04a8f794385759c2f7d1e4eac40909f3fe088d4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([b93fc4d](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/b93fc4d4b1181e8ba1e9ac278b974433ccbac309))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([8780b96](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/8780b96225f448feb6d7d28806c1836c73823c1e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#109](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/109)) ([4f1491b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/4f1491b3278df75872e019ff3780d33c6d6224f9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#116](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/116)) ([9cd9c34](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9cd9c34e21c2ba858d35d49f9d969b71426e363d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.1.0 to 0.1.1 ([bfa1f24](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/bfa1f24196be139e1e9455a70ca6be0c9f6fa298))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.2 ([456f438](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/456f438c61d031a1d186b83706b737fe7dced6ca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.2 to 0.2.4 ([1d39abb](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1d39abbe17db2edfa7c19ede9da9984596dbf98c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.1 ([73c8358](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/73c8358edbf14f8dc00779b116391fe21635cdb1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([77d43b4](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/77d43b46bd8733a3c22dc39ca87242bb0b20ab90))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.1 ([02a6f27](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/02a6f279cd88bf87c00dc1054a45f36f4a378082))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([a5e24e7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/a5e24e789c15e23a8b1e94ae9d783ecbec74169d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([09fca80](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/09fca80240372032de912efc7d209268afdf408b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([f28e284](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/f28e284f18cc0ba4dd04644d11695db436e2eff9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([96825a3](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/96825a35ce1da1800dd31b97c560e29085f52b9b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([76567d5](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/76567d50842d09bc663693973301292af5374849))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([bc54b21](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/bc54b2100ce578bc9c986445a2cfc0ecf1fae67a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([2bd6b36](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/2bd6b360f706e296ab28dad48786a852c05538a1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([5bdf8c7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5bdf8c7ed21a7f23544beb8fea3fb62e8ef32df5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([dde1a7a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/dde1a7af38253ebdab5902a49fd06082c743f1cd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#106](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/106)) ([580d99a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/580d99aa6c9fc29cc207e25e86687b3a0deceafb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.0 to 0.1.1 ([df6dbe1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/df6dbe145bc99bc55f775374d3fb41c7d3d387fc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([9decbe6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9decbe6156ddd55db0bb112edaa19a6734d9d7b1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.2 ([4bd2d7d](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/4bd2d7d4ebb940b408244aa2c2f6de74b1a335f0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.2 to 0.2.4 ([7474dae](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7474dae5c713282390a5623ec44a58b1f97c51d1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.1 ([cc8115f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cc8115f1bb9d1c8847af73d34e5147038f3cc4db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([ec229af](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/ec229afa5d475e8e9dc387422b2958149c1a31e8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.1 ([75a04cd](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/75a04cdc5b209cb96fde62eb8c5c6b5635896969))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([b1e4a9e](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/b1e4a9eec7a6c24f86bcda4dc4b61a4abf38995b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([44f016c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/44f016c4062285734b3775b2bb3c32df7a35cd06))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([5523056](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/55230565e99a0131c487d959060c6b91e8ac52e4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([1163360](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/11633607a8dfc3af234d8c13732466c767ac0d61))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([2995768](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/299576803003e62955019e5b7d368de927ad0b87))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([8a4264c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/8a4264c3a80a34dae3c8d648d7adf173ee11fed9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([27d6a65](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/27d6a65c289e270c4f0d978bdefea9d55b170133))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([960d9ef](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/960d9ef8962666d639829002f2e89b6444b592f3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([16850af](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/16850afb7a1639acadc8df617638822ce89a8ebb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#105](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/105)) ([0f3db75](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0f3db75872024f34c7f9516699c5237b6d26f0cb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.0 to 0.1.1 ([151d2d4](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/151d2d4995742263839f5403a79ee5e468c6131d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.1 to 0.2.1 ([84da6eb](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/84da6eb2027884fb3fe2d0d4966f0ad791b61992))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.1 to 0.2.2 ([7e8e005](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7e8e005e2026db55f5fe8b43d172da18b8081c89))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.2 to 0.2.4 ([455f059](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/455f05990e76731dde7259babb2e2121742acc19))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.4 to 0.3.1 ([fb88e3b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/fb88e3b0ed7c720c886b28376181b62b0adb4241))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([b2badda](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/b2baddaef36fd07804d82a6c47a9bee001ea9564))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.1 ([59aec9f](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/59aec9fb17a44ea56812f6c07228e9d77f14bd19))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([9b99f46](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9b99f4622f2bbea48737f44fc96008669eec484f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([c20ca39](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c20ca395c99f13c28105d95a2faa41219add4aa2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([699307a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/699307a8d409394c719daeccecc56629b576d465))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([d7398b0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d7398b01633836dd072f6bef770fa6d7865d786b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([995ce56](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/995ce5683b908681fbea198596328c6b783ac959))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0fad1fc](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0fad1fc7b6813ea4c7ac602f4c842524c021010b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([7cf072e](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7cf072ee8dfb892f3cb8131aa305cc99b721b0c1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0dea2b3](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0dea2b38f25faf8f08b5a86a069193cb8607b662))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.0 to 0.1.1 ([38df0c9](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/38df0c9b3808bb4629b798f75c1d4f35a2fe739d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.1 to 0.2.1 ([6964b5c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6964b5c9a1dc69a4d2faa1f773cc9bd7df9b45c4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([1feb145](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1feb145aa326b662fc84ce381c6b35b423bfea30))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.1 ([9e8dc3b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9e8dc3b47d63554e572c2e192336a45fae061fd0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([c80b60a](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c80b60a310dd2186e84f90baae76105dec81a725))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.1 ([cebdd52](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cebdd52b8ed25f6142082d38e0fc1901eeaa9205))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([20f7180](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/20f7180cd7210bb452129909778c0f802902b721))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([6894ca8](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/6894ca8094c7b60fcda4b8c506fce9695af651b8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([93127e3](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/93127e3b5736ae17eb6f3263224703324bf3c69b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([624d35b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/624d35b622b0474a9e3e5eb74d943c52687d4ddc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([edb2d07](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/edb2d0717c401d43d133116324f9f3f0d0d66539))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([917d0ec](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/917d0ece87fca2a2e825094123827aaaa743894e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([3a93ed7](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/3a93ed7fced7fefd3d721744f68df21ff1d8f517))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([921bece](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/921bece3cf21fa140f4deb9d9a4fc0545eac9aa1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([#101](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/101)) ([c07d37d](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c07d37deab083bbf9d248da167d294941dc29b64))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([#108](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/108)) ([e956bbe](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/e956bbeffcad85328624d93942dca8bfe97ecce8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.0 to 0.1.1 ([56aeafb](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/56aeafbb1c71c330f28ea5533648a9473493af7e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.1 to 0.2.1 ([cc93abf](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cc93abf79f5a0561e22826bbbc7e5c27baac90b5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.2 ([ed304b6](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/ed304b6f5afc2faa9452fee28ae07c0c4b69a416))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.2 to 0.2.4 ([df93e45](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/df93e45e641c257b1c4e4d51d9da7654549ff8f3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.1 ([99f41b0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/99f41b056edfa8ebcaee75c554cf89faff4f064d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([2682b06](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/2682b0633fb6a588a1668812571cf6d054970b03))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.1 ([49a6053](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/49a605397acd80ce29f3f0903331be5b3538c5c1))
* **deps:** bump diag::terraform-azurerm-diagnostics ([193a98b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/193a98b6b99ba7deb99c05b6ac591aa905099155))
* **deps:** bump diag::terraform-azurerm-diagnostics from 1.1.0 to 1.1.4 ([1a026fe](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1a026fefdfd87e2168241653f8651e2ba94e8414))
* **deps:** bump the org-actions group with 5 updates ([#122](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/122)) ([c004f3b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/c004f3b8da6b9712aebcad66b5eb890868cc5a4d))
* mass update push by coalforge ([92961ea](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/92961eacef61e0313946305d8839bc5829c686a6))
* remove obsolete update-readme-tree.sh script ([5b8d79d](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/5b8d79dac5a6b0ac728552b334eae62bbc97c7ec))
* remove obsolete update-readme-tree.sh script ([79fab2c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/79fab2c509deb2bd91cf2e1af48cf7098ca3ad09))
* remove old LICENSE file ([1f0a688](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/1f0a688a32cfd187dcf003286b73e6aa594e829c))
* remove old LICENSE file ([cee0719](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/cee0719021aa6baacdf1dc095f846795697b5d52))
* update CODEOWNERS ([d4ceac9](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/d4ceac98f4a65d185a1e599a67787a10d53dfaab))
* update CODEOWNERS ([65ce415](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/65ce4150d2ca928ec3368292a763c9235474060c))
* update org-release.yml to v0.2.1 ([#38](https://github.com/Coalfire-CF/terraform-azurerm-vnet/issues/38)) ([e0cc1fa](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/e0cc1fabc8b1bb3f0ebf75a39083a769c775864e))
* update PR template ([0c73552](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0c73552573f0bdd1c7bf85b85c5d5ad5e0df54b1))
* update README tree ([7f05711](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/7f05711ec6867dbf4c2eac6b196d238dc27ab790))
* update README tree ([40ae122](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/40ae1226ecbc48afba526c314ea5cb558d349f65))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-vnet/compare/v1.0.4...v1.1.0) (2025-10-23)


### Features

* initialize dependabot (coalforge) ([18eeca1](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/18eeca16b5af64c6de2dc0042c2ce9d38d2c950c))
* initialize dependabot (coalforge) ([82def0b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/82def0bd41b87ec2f02ff28d6cfa4997cdd0b46f))
* initialize release-please (coalforge) ([67d9c1c](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/67d9c1c62c14d6c905bb5b7d9201130c65ed5af3))
* initialize release-please (coalforge) ([0eee57b](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/0eee57bc2d537b9f17eebc0749b2e64aa62379a0))


### Bug Fixes

* dns zone config ([8b0be84](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/8b0be843289bcc92a6bea9f1f7d2810db382d955))


### Miscellaneous

* refresh dependabot.yml & TF sources ([970b419](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/970b4190a998877c3a9bf34fcc4d18b94afb8318))
* refresh dependabot.yml & TF sources ([16a8249](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/16a8249e2f543b442fdee1c5a5ad675f58377d6b))
* Sync template files ([9b6f111](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/9b6f111b89f9121b0956eeca3ea0343c520d7fe4))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([2c97a1e](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/2c97a1e1012cf476a7e4d077251c0ca4226acc74))
* update README tree ([ca38119](https://github.com/Coalfire-CF/terraform-azurerm-vnet/commit/ca38119b0a3285706365e82791d8f5a68da8b7ef))
