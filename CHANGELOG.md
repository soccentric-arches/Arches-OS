# Changelog

Notable changes to this repository, newest first.

## Unreleased

- Add the proprietary license notice, contributing guide, security policy and this changelog.

## 2026-12-27

- Standardise README and add getting started guide and system diagram

## 2026-12-23

- Write the company name as SOCCENTRIC
- Switch license from MIT to AGPL-3.0, with a production license option

## 2026-12-06

- build: pass --update to kas so layer repos are refreshed
- build: production and IV&V images

## 2026-12-04

- build: bump meta-arches (https source fetches)
- build: no-sudo setup; .basecamp.yml runs make only
- ci: install docker-buildx for BuildKit builds [skip ci]
- ci: set up Basecamp pipeline for a clean runner [skip ci]

## 2026-12-03

- Add Basecamp pipeline [skip ci]

## 2026-12-02

- fix(kas): pin the packagegroup QA fix
- fix(kas): pin the fixed meta-arches commit
- fix(kas): pin the meta-arches layer to an existing commit
- fix(kas): pin the instrumentation layer to an existing commit
- fix(kas): use master branches for the Arches layers
- build: make the Docker build the default make target

## 2026-12-01

- Initial public release of Arches-OS
