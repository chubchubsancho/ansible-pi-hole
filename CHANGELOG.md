# Changelog

## [2.5.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.4.0...v2.5.0) (2026-12-21)


### Features

* **pi-hole:** update dependency pi-hole/pi-hole to v6.7 ([f1e929b](https://github.com/chubchubsancho/ansible-pi-hole/commit/f1e929be2ce7834d82b502fd4741b29f9abad8c9))

## [2.4.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.3.0...v2.4.0) (2026-11-13)


### Features

* **pi-hole:** update dependency pi-hole/pi-hole to v6.6 ([2334622](https://github.com/chubchubsancho/ansible-pi-hole/commit/2334622aafe85ce565c97a88fb2403a7405c87d6))


### Bug Fixes

* **config:** create /etc/pihole with mode 0755 for Pi-hole v6.6 ([cb46e56](https://github.com/chubchubsancho/ansible-pi-hole/commit/cb46e561b59f9fa0ec57e3b9a40011e1dc45ff2c))

## [2.3.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.2.1...v2.3.0) (2026-10-17)


### Features

* **pi-hole:** update dependency pi-hole/pi-hole to v6.5 ([a76fbf0](https://github.com/chubchubsancho/ansible-pi-hole/commit/a76fbf0ac978e359d4c77e50b0152e76f7551abd))


### Bug Fixes

* **config:** template pihole.toml 0640 to match Pi-hole v6.5 ([f8fb77c](https://github.com/chubchubsancho/ansible-pi-hole/commit/f8fb77c2fd55172bdab57a6f93c0a98c03de0bec))

## [2.2.1](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.2.0...v2.2.1) (2026-08-10)


### Bug Fixes

* **config:** template pihole.toml with the mode it actually keeps ([603ca15](https://github.com/chubchubsancho/ansible-pi-hole/commit/603ca15dca86a5068e160e3d8ea81efa3be3cc05))
* **template:** render arrays the way pihole-FTL writes them ([92d1684](https://github.com/chubchubsancho/ansible-pi-hole/commit/92d1684759a5d5aca03adcf60a2a9af06f5eb1db))

## [2.2.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.1.3...v2.2.0) (2026-08-10)


### Features

* support RedHat-family hosts ([fd73fcd](https://github.com/chubchubsancho/ansible-pi-hole/commit/fd73fcdfc2cad5d4d6ee857be152ee3912df52d2))


### Bug Fixes

* add missing become to RedHat prerequisites task ([8009740](https://github.com/chubchubsancho/ansible-pi-hole/commit/8009740123869aa4ddbb8514b2d7768e094b77d1))

## [2.1.3](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.1.2...v2.1.3) (2026-08-10)


### Bug Fixes

* **pi-hole:** update dependency pi-hole/pi-hole to v6.4.3 ([8180dd0](https://github.com/chubchubsancho/ansible-pi-hole/commit/8180dd04c5003ee47d1ba5c7538019f8e87df206))
* **template:** sync pihole.toml with pihole-FTL v6.7 schema ([dce3715](https://github.com/chubchubsancho/ansible-pi-hole/commit/dce3715dedf364f8555e9eddad017dafb7ab80f6))

## [2.1.2](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.1.1...v2.1.2) (2026-04-04)


### Bug Fixes

* **pi-hole:** update dependency pi-hole/pi-hole to v6.4.1 ([528759c](https://github.com/chubchubsancho/ansible-pi-hole/commit/528759cd9f5055afd6155b1e84d22d702086bf27))
* **template:** add missing macNames setting to pihole.toml.j2 ([b49524b](https://github.com/chubchubsancho/ansible-pi-hole/commit/b49524b1ae5e08c08e915602e6a54a91a067d446))

## [2.1.1](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.1.0...v2.1.1) (2026-03-28)


### Bug Fixes

* **config:** quote some configuration values ([2db2efb](https://github.com/chubchubsancho/ansible-pi-hole/commit/2db2efb5f28499d132d47fed0e173c7f90dd943b))
* **template:** correct Jinja tag for api excludedomains block ([8030839](https://github.com/chubchubsancho/ansible-pi-hole/commit/8030839f6e45a0eb54da8fb0cfeb19d3a90cf2a5))

## [2.1.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v2.0.0...v2.1.0) (2026-02-18)


### Features

* **pi-hole:** update dependency pi-hole/pi-hole to v6.4 ([c5a94d5](https://github.com/chubchubsancho/ansible-pi-hole/commit/c5a94d51df6b5ad47e5b54fb5d397d06b853b3f3))

## [2.0.0](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.6...v2.0.0) (2026-02-09)


### ⚠ BREAKING CHANGES

* **pi-hole:** upgrade to pi_hole v6.3
* **install:** review install and configure process

### Features

* **config/database:** add configuration for database ([a13206e](https://github.com/chubchubsancho/ansible-pi-hole/commit/a13206e7a980c274ec40355330b5f8d51d01c0fd))
* **config/debug:** add configuration for debug ([a62cc3a](https://github.com/chubchubsancho/ansible-pi-hole/commit/a62cc3a22a6607c9d84a5e910ce2d7b304c5bf70))
* **config/dhcp:** add configuration for dhcp ([b2681e7](https://github.com/chubchubsancho/ansible-pi-hole/commit/b2681e7fe1535e54a3d7f42f3a77555a5a8fd598))
* **config/dns:** add configuration for dns ([b7ccda3](https://github.com/chubchubsancho/ansible-pi-hole/commit/b7ccda3cb56af5a225f5819ba5a6dcb3e955ce1c))
* **config/files:** add configuration for files ([33545ef](https://github.com/chubchubsancho/ansible-pi-hole/commit/33545ef1fcb4371b8813dc20f0a1582c365ab614))
* **config/misc:** add configuration for misc ([399e621](https://github.com/chubchubsancho/ansible-pi-hole/commit/399e621218b682764b8224111069c45e3b5d286b))
* **config/resolver:** add configuration for resolver ([9633e7e](https://github.com/chubchubsancho/ansible-pi-hole/commit/9633e7e62d5c1169e59c5b77ff6a3e5da2e23cca))
* **config/webserver:** add configuration for webserver ([cde6ef0](https://github.com/chubchubsancho/ansible-pi-hole/commit/cde6ef014f75784a18e4f99f59518b6b8ab7c951))
* **install:** review install and configure process ([46f349f](https://github.com/chubchubsancho/ansible-pi-hole/commit/46f349f5ab76d0f507cf3e8c649f50d0c788e743))
* **pi-hole:** upgrade to pi_hole v6.3 ([5484fe2](https://github.com/chubchubsancho/ansible-pi-hole/commit/5484fe295cbe7fe777bdfc4f9a1c26f06034e62b))


### Bug Fixes

* **confg:** fix bad indent in render on conditional value ([c92f8f6](https://github.com/chubchubsancho/ansible-pi-hole/commit/c92f8f643de4aa683434534a97f2cbc002a125d7))
* **config:** add config comment for idempotence ([bb91c6b](https://github.com/chubchubsancho/ansible-pi-hole/commit/bb91c6baba70f52fd4dadee8238678d541bc7f7f))
* **config:** update config file for idempotency ([d6c3cc0](https://github.com/chubchubsancho/ansible-pi-hole/commit/d6c3cc0d326e3272ed73cf9e12ecff333b07c46a))
* **configure:** fix pihole-FTL.config permission ([bee2861](https://github.com/chubchubsancho/ansible-pi-hole/commit/bee286151f768fa468aeda948e9481a724d5127e))
* **install:** implement intelligent config comparison for pihole.toml idempotence ([5aaec1a](https://github.com/chubchubsancho/ansible-pi-hole/commit/5aaec1a2bff1c69ce5df7ccff4e8a3c28c860e16))

## [1.2.6](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.5...v1.2.6) (2023-04-12)


### Bug Fixes

* **configure:** add become true to task ([677d570](https://github.com/chubchubsancho/ansible-pi-hole/commit/677d570c7266e3a028954fa14ee4d93e42e74eca))
* **handler:** add becom true ([606c4fc](https://github.com/chubchubsancho/ansible-pi-hole/commit/606c4fc7245b65e591546ede098ec031b1a19aca))
* **install:** add become true to task ([0f6a60e](https://github.com/chubchubsancho/ansible-pi-hole/commit/0f6a60e66180eb6660208e45e6fe40fe37bb38c3))
* **molecule:** add cgroupns_mode ([9b1e921](https://github.com/chubchubsancho/ansible-pi-hole/commit/9b1e921b33e527d7b09e4cf35c5a20c77956b05a))
* **molecule:** do not use pre-build image ([710edfb](https://github.com/chubchubsancho/ansible-pi-hole/commit/710edfb181dce0fbce1d34d2f86f466871a5bdc0))
* **pihole:** use generic service module ([68dc9f0](https://github.com/chubchubsancho/ansible-pi-hole/commit/68dc9f0e39da0169b712f2fbb293d0a6419254c1))
* **prerequisite:** add become true to task ([e42501d](https://github.com/chubchubsancho/ansible-pi-hole/commit/e42501d2dc689ec6a940f3075fa7bf270c7f987d))


### Continuous Integration

* **molecule:** no more fix molecule-docker version ([e8370d1](https://github.com/chubchubsancho/ansible-pi-hole/commit/e8370d1fb3bfe9bee6bb2aa5cbb351e9bd02880d))


### Miscellaneous Chores

* **molecule:** use ansible user to run playbook ([6c98a1a](https://github.com/chubchubsancho/ansible-pi-hole/commit/6c98a1a1b7cd5752f80cfffa9f95006ccdda8872))

## [1.2.5](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.4...v1.2.5) (2022-10-12)


### Bug Fixes

* **lint:** use fqdn for include_tasks ([c0da751](https://github.com/chubchubsancho/ansible-pi-hole/commit/c0da75120a940d9a9004045aceccbda58279ab62))


### Continuous Integration

* **release-please:** use PAT instead of GITHUB_TOKEN ([50f5b8c](https://github.com/chubchubsancho/ansible-pi-hole/commit/50f5b8ca941d8c0ccd8eec0626c90887737399df))

## [1.2.4](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.3...v1.2.4) (2022-10-04)


### Continuous Integration

* **publish:** fix job name ([84510a5](https://github.com/chubchubsancho/ansible-pi-hole/commit/84510a532ce30181def9eae2ee223b9aa358cbb1))


### Miscellaneous Chores

* **README:** add badge ([7f61355](https://github.com/chubchubsancho/ansible-pi-hole/commit/7f61355442ad9fe49073ee41e00134fc9a1a7841))

## [1.2.3](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.2...v1.2.3) (2022-10-04)


### Continuous Integration

* **molecule:** change event that trigger ([9552a11](https://github.com/chubchubsancho/ansible-pi-hole/commit/9552a11ffe6cb5e57b0d16e752ca793a0167e2cb))
* **publish:** do not trigger on prereleased ([4d7d30a](https://github.com/chubchubsancho/ansible-pi-hole/commit/4d7d30a6b634f82d7a1a185c436388d7c9e31357))

## [1.2.2](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.1...v1.2.2) (2022-10-04)


### Bug Fixes

* **molecule:** fix molecule-docker version to 2.0.0 ([322fb02](https://github.com/chubchubsancho/ansible-pi-hole/commit/322fb0216397c18a7909c19eab01bf7cc7ee70cd))


### Continuous Integration

* **publish:** create import role workflow ([99ed6b8](https://github.com/chubchubsancho/ansible-pi-hole/commit/99ed6b86433632141a1c5c6ff35aeb6ae55e459a))

## [1.2.1](https://github.com/chubchubsancho/ansible-pi-hole/compare/v1.2.0...v1.2.1) (2022-09-12)


### Bug Fixes

* **linter:** respect task name must start with upper case ([5687411](https://github.com/chubchubsancho/ansible-pi-hole/commit/5687411c865504d4327e8e12d8de6e6365d14a1a))


### Continuous Integration

* **release:** automate release process ([dd2376b](https://github.com/chubchubsancho/ansible-pi-hole/commit/dd2376b45523488e4ea08aad48c3b7c679414675))
* review linter and test workflow ([f228358](https://github.com/chubchubsancho/ansible-pi-hole/commit/f2283586768c175fb47b501c91b4b01ce8a3de57))


### Miscellaneous Chores

* **contributing:** add CONTRIBUTING guide ([f300a5a](https://github.com/chubchubsancho/ansible-pi-hole/commit/f300a5a39b6137069d92959cf67be7ed558038ed))
* **meta:** remove fedora ([e83dd39](https://github.com/chubchubsancho/ansible-pi-hole/commit/e83dd393d8285974298e31606dc3d608e11bc42e))
* **release-please:** configure release-please ([937538e](https://github.com/chubchubsancho/ansible-pi-hole/commit/937538eb5028d8a7cf670811497d7754147f31db))
