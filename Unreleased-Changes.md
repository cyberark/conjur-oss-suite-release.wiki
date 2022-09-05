# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-09-05

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.18.1 (2022-08-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.1)
- [cyberark/conjur v1.18.2 (2022-09-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.2)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.18.2...HEAD)

### Conjur SDK

- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.10.1...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/cyberark-conjur-cli/compare/v7.1.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.4...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.6...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.23.7...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.4.4...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.14...HEAD)

### Summon


## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.18.1](https://github.com/cyberark/conjur/releases/tag/v1.18.1) (2022-08-01)

#### Changed
- Migrates OIDC Provider list to be accessable via an unauthentated
endpoint. This is not a concern as logins using this endpoint already
display the redirect endpoint on the login page.
[cyberark/conjur#2625](https://github.com/cyberark/conjur/pull/2625)

### [cyberark/conjur v1.18.2](https://github.com/cyberark/conjur/releases/tag/v1.18.2) (2022-09-01)

#### Changed
- Reduces debug log verbosity.
[cyberark/conjur#2639](https://github.com/cyberark/conjur/pull/2639)
