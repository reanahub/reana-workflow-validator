<!-- markdownlint-disable MD013 -->
<!-- markdownlint-disable MD024 -->

# Changelog

## [0.95.1-alpha.1](https://github.com/reanahub/reana-workflow-validator/compare/0.95.0-alpha.1...0.95.1-alpha.1) (2026-12-29)


### Build

* **python:** accept Snakemake workflows using XRootD storage ([#20](https://github.com/reanahub/reana-workflow-validator/issues/20)) ([aa90d38](https://github.com/reanahub/reana-workflow-validator/commit/aa90d385398aba72359b6560662ffb39f11972f9))
* **python:** bump reana-commons for restart validation ([#14](https://github.com/reanahub/reana-workflow-validator/issues/14)) ([56f8742](https://github.com/reanahub/reana-workflow-validator/commit/56f874283344db659c0ba7d6e156329432abaade))
* **python:** declare licence without deprecated classifier ([#16](https://github.com/reanahub/reana-workflow-validator/issues/16)) ([c7dbfee](https://github.com/reanahub/reana-workflow-validator/commit/c7dbfeea0e8d666c81a5bb727095f130c6622230))
* **python:** pin Yadage packages to match the engine ([#12](https://github.com/reanahub/reana-workflow-validator/issues/12)) ([73b2367](https://github.com/reanahub/reana-workflow-validator/commit/73b2367afafaddad139ea95af8dcf90337345d54))
* **python:** require Python 3.12 or later ([#23](https://github.com/reanahub/reana-workflow-validator/issues/23)) ([a2c4d16](https://github.com/reanahub/reana-workflow-validator/commit/a2c4d16a44b2f60f9277b0a5b49ab6abadcf1940))
* **python:** use Yadage pins from reana-commons ([#13](https://github.com/reanahub/reana-workflow-validator/issues/13)) ([1b87fd2](https://github.com/reanahub/reana-workflow-validator/commit/1b87fd22e52f535ff915e601d0b6340fc8f84e04))


### Continuous integration

* **actions:** upgrade GitHub actions to latest versions ([#18](https://github.com/reanahub/reana-workflow-validator/issues/18)) ([8c3e075](https://github.com/reanahub/reana-workflow-validator/commit/8c3e07536f1988633355b7c33b9ef45d1158d074))
* **docker:** remove unused image release job ([#17](https://github.com/reanahub/reana-workflow-validator/issues/17)) ([f3186f5](https://github.com/reanahub/reana-workflow-validator/commit/f3186f558813bcd98a7829d21c590e0e6e95b664))
* **run-tests:** use clear headings and highlight errors ([#22](https://github.com/reanahub/reana-workflow-validator/issues/22)) ([de29481](https://github.com/reanahub/reana-workflow-validator/commit/de29481844c9cfab99b5c16bf3399e6cb4100769))

## 0.95.0-alpha.1

### Features

* Add sandboxed workflow specification loading for Serial, CWL, Yadage and
  Snakemake workflows.
