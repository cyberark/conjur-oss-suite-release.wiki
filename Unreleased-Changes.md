# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2020-12-28

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.1...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.2...HEAD)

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

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.1...HEAD)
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

### [cyberark/conjur-cli v6.2.3](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.3) (2020-12-22)

#### Fixed
- The Conjur CLI now raises a proper error when trying to rotate a non-existing
user's API key.
[cyberark/conjur#979](https://github.com/cyberark/conjur/issues/979)
