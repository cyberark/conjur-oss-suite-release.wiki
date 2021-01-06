# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-01-06

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.1...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.3 (2020-12-30)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.3)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.3...HEAD)

### Conjur SDK

- [cyberark/conjur-cli v6.2.3 (2020-12-22)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.3)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.0...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.1...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity v0.3.2 (2020-12-29)](https://github.com/cyberark/ansible-conjur-host-identity/releases/tag/v0.3.2)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.1...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.3...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur-oss-helm-chart v2.0.3](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.3) (2020-12-30)

#### Added
- The Conjur OSS helm chart has Community support for deploying Conjur OSS to
OpenShift 4.x.
[cyberark/conjur-oss-helm-chart#60](https://github.com/cyberark/conjur-oss-helm-chart/issues/60)

#### Changed
- The default Postgres server version is incremented to 10.15 from 10.14.
[cyberark/conjur-oss-helm-chart#120](https://github.com/cyberark/conjur-oss-helm-chart/issues/120)

#### Fixed
- Conjur pod no longer fails on restarts when the Conjur cluster is helm
installed with the automatic Conjur account creation feature enabled (e.g.
with --set account.create=true). The Conjur startup command is revised to
check if the account exists before starting the server with the flag used to
create it.
[cyberark/conjur-oss-helm-chart#119](https://github.com/cyberark/conjur-oss-helm-chart/issues/119)

### [cyberark/conjur-cli v6.2.3](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.3) (2020-12-22)

#### Fixed
- The Conjur CLI now raises a proper error when trying to rotate a non-existing
user's API key.
[cyberark/conjur#979](https://github.com/cyberark/conjur/issues/979)

### [cyberark/ansible-conjur-host-identity v0.3.2](https://github.com/cyberark/ansible-conjur-host-identity/releases/tag/v0.3.2) (2020-12-29)

#### Changed
- Summon and Summon-Conjur default versions are updated to v0.8.3 and v0.5.3,
respectively.
[cyberark/ansible-conjur-host-identity#45](https://github.com/cyberark/ansible-conjur-host-identity/issues/45)
- [Added retries](https://github.com/cyberark/ansible-conjur-host-identity/pull/32)
to tasks/identity/Request identity from Conjur. This will increase the reliability
of host factory requests without introducing any extra delay if the first request succeeds.

#### Deprecated
- Support for Conjur Enterprise v4 is deprecated in this release. It will be removed
in the next release.
[cyberark/ansible-conjur-host-identity#45](https://github.com/cyberark/ansible-conjur-host-identity/issues/45)

#### Removed
- Support for Ansible versions lower than 2.8 is removed in this release since
these versions are already well past end of life. For Ansible 2.9+, we now
recommend that users leverage the [Conjur Ansible collection](https://github.com/cyberark/ansible-conjur-collection)
instead of this project.
[cyberark/ansible-conjur-host-identity#45](https://github.com/cyberark/ansible-conjur-host-identity/issues/45)
