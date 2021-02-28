# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-02-28

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.3 (2021-02-22)](https://github.com/cyberark/conjur/releases/tag/v1.11.3)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.3...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.3...HEAD)

### Conjur SDK

- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go v0.7.0 (2021-02-10)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.7.0...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.1.6...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.1.4...HEAD)
- [cyberark/conjur-authn-k8s-client v0.19.1 (2021-02-08)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.1)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.1...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.2...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.2...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.3...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.3](https://github.com/cyberark/conjur/releases/tag/v1.11.3) (2021-02-22)

#### Changed
- Conjur now raises a RoleNotFound error when trying to authenticate a
non-existing host in authn-k8s.
[cyberark/conjur#2046](https://github.com/cyberark/conjur/issues/2046)

#### Fixed
- Conjur now raises a new ServiceIdMissing error if the service-id param is
missing in an authentication request for the OIDC authenticator.
[cyberark/conjur#2004](https://github.com/cyberark/conjur/issues/2004)

### [cyberark/conjur-api-go v0.7.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0) (2021-02-10)

#### Added
- RetrieveBatchSecretsSafe method which allows the user to specify use of the Accept: base64
header in batch retrieval requests. This allows for the retrieval of binary secrets from Conjur.
[cyberark/conjur-api-go#88](https://github.com/cyberark/conjur-api-go/issues/88)

#### Changed
- Updated Go versions to 1.15

### [cyberark/conjur-authn-k8s-client v0.19.1](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.1) (2021-02-08)

#### Changed
- The Authenticate method now parses the authentication response and writes it
to the token file, without the need to call ParseAuthenticationResponse.
This is a breaking change for software that leverages the
github.com/cyberark/conjur-authn-k8s-client/pkg/authenticator
Go package (e.g. Secretless and Secrets Provider for Kubernetes); users of the
Authn-K8s client Docker image are not impacted by this change.
[cyberark/conjur-authn-k8s-client#180](https://github.com/cyberark/conjur-authn-k8s-client/issues/180)
- The project Golang version is updated from the end-of-life v1.12 to the latest
version v1.15.
[cyberark/conjur-authn-k8s-client#206](https://github.com/cyberark/conjur-authn-k8s-client/issues/206)
- Improve the error message raised when the username doesn't include the host/ prefix
[cyberark/conjur-authn-k8s-client#212](https://github.com/cyberark/conjur-authn-k8s-client/pull/212)
