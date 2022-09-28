# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-09-28

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.18.1 (2022-08-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.1)
- [cyberark/conjur v1.18.2 (2022-09-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.2)
- [cyberark/conjur v1.18.3 (2022-09-07)](https://github.com/cyberark/conjur/releases/tag/v1.18.3)
- [cyberark/conjur v1.18.4 (2022-09-11)](https://github.com/cyberark/conjur/releases/tag/v1.18.4)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.18.4...HEAD)

### Conjur SDK

- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.10.1...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/cyberark-conjur-cli/compare/v7.1.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.5...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.6...HEAD)
- [cyberark/conjur-authn-k8s-client v0.23.8 (2022-08-31)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.8)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.4.4...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection v1.2.0 (2020-09-01)](https://github.com/cyberark/ansible-conjur-collection/releases/tag/v1.2.0)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.3...HEAD)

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

### [cyberark/conjur v1.18.3](https://github.com/cyberark/conjur/releases/tag/v1.18.3) (2022-09-07)

#### Security
- Remove code and state from the debug logs
[conjurinc/conjur-ui#2644](https://github.com/cyberark/conjur/pull/2644)

### [cyberark/conjur v1.18.4](https://github.com/cyberark/conjur/releases/tag/v1.18.4) (2022-09-11)

#### Added
- Adds support for authorization token in header in OIDC authenticator.
[cyberark/conjur#2637](https://github.com/cyberark/conjur/pull/2637)

### [cyberark/conjur-authn-k8s-client v0.23.8](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.8) (2022-08-31)

#### Changed
- Update Cluster Prep Helm chart to support namespace label-based authentication.
[cyberark/conjur-authn-k8s-client#482](https://github.com/cyberark/conjur-authn-k8s-client/pull/482)

### [cyberark/ansible-conjur-collection v1.2.0](https://github.com/cyberark/ansible-conjur-collection/releases/tag/v1.2.0) (2020-09-01)

#### Added
- Add state variable to Conjur Ansible role, which can be used to cleanup
configuration and identity artifacts created on managed nodes.
[cyberark/ansible-conjur-collection#176](https://github.com/cyberark/ansible-conjur-collection/pull/176)

#### Changed
- Lookup plugin now retries variable retrieval 5 times before accepting a
failure response.
[cyberark/ansible-conjur-collection#60](https://github.com/cyberark/ansible-conjur-collection/pull/60)

#### Removed
- End support for Python 2.
[cyberark/ansible-conjur-collection#69](https://github.com/cyberark/ansible-conjur-collection/pull/69)
