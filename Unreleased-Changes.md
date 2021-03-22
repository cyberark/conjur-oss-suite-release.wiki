# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-03-22

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.4 (2021-03-09)](https://github.com/cyberark/conjur/releases/tag/v1.11.4)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.4...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.3...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.3...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.7.1...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.0...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.1...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.3...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.3...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur v0.5.4 (2021-03-16)](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.4)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.4...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.4](https://github.com/cyberark/conjur/releases/tag/v1.11.4) (2021-03-09)

#### Security
- Updated Rails to 5.2.4.5 to address CVE-2021-22880.
[cyberark/conjur#2056](https://github.com/cyberark/conjur/issues/2056)

### [cyberark/summon-conjur v0.5.4](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.4) (2021-03-16)

#### Added
- Update conjur-api-go dependency to v0.7.1.
- Preliminary support for building Solaris binaries.
[cyberark/summon-conjur#67](https://github.com/cyberark/summon-conjur/issues/67)

#### Fixed
- Verbose debug output with the -v flag, silently lost in v0.5.3 due to changes
to the logging interface in
[conjur-api-go](https://github.com/cyberark/conjur-api-go), is reintroduced.
[cyberark/summon-conjur#77](https://github.com/cyberark/summon-conjur/issues/77)
