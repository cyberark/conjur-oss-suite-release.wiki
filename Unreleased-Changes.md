# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-03-10

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.3 (2021-02-22)](https://github.com/cyberark/conjur/releases/tag/v1.11.3)
- [cyberark/conjur v1.11.4 (2021-03-09)](https://github.com/cyberark/conjur/releases/tag/v1.11.4)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.3...HEAD)

### Conjur SDK

- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go v0.7.0 (2021-02-10)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0)
- [cyberark/conjur-api-go v0.7.1 (2021-03-01)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.1)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack v2.2.0 (2020-03-01)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.0)
- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.0...HEAD)
- [cyberark/conjur-service-broker v1.1.5 (2021-03-01)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.1.5)
- [cyberark/conjur-authn-k8s-client v0.19.1 (2021-02-08)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.1)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.1...HEAD)
- [cyberark/secrets-provider-for-k8s v1.1.3 (2021-03-01)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.3)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.3 (2020-03-04)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.3)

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

### [cyberark/conjur v1.11.4](https://github.com/cyberark/conjur/releases/tag/v1.11.4) (2021-03-09)

#### Security
- Updated Rails to 5.2.4.5 to address CVE-2021-22880
[cyberark/conjur#2056](https://github.com/cyberark/conjur/issues/2056)

### [cyberark/conjur-api-go v0.7.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0) (2021-02-10)

#### Added
- RetrieveBatchSecretsSafe method which allows the user to specify use of the Accept: base64
header in batch retrieval requests. This allows for the retrieval of binary secrets from Conjur.
[cyberark/conjur-api-go#88](https://github.com/cyberark/conjur-api-go/issues/88)

#### Changed
- Updated Go versions to 1.15

### [cyberark/conjur-api-go v0.7.1](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.1) (2021-03-01)

#### Fixed
- Resources method no longer sends improperly URL-encoded query strings when
filtering resources with the "Search" parameter. Previously, if you used a
"Search" value that included a slash "/", the client would return no results
even if the server had matching resources due to an issue with the URL-encoding.
[cyberark/conjur-api-go#93](https://github.com/cyberark/conjur-api-go/issues/93)

### [cyberark/cloudfoundry-conjur-buildpack v2.2.0](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.0) (2020-03-01)

#### Added
- Support for using Summon environments in the secrets.yml file. Users can now
divide their secrets.yml files into environments and specify which
environment's secrets should be loaded at runtime using the new
SECRETS_YAML_ENVIRONMENT environment variable. See the
[README](https://github.com/cyberark/cloudfoundry-conjur-buildpack/#using-environments-in-your-secretsyml)
for more information.
[cyberark/cloudfoundry-conjur-buildpack#44](https://github.com/cyberark/cloudfoundry-conjur-buildpack/issues/44)

#### Removed
- Support for using the Buildpack with Conjur Enterprise v4. We recommend
users migrate to Dynamic Access Provider v11+ or Conjur OSS v1+.
[cyberark/cloudfoundry-conjur-buildpack#86](https://github.com/cyberark/cloudfoundry-conjur-buildpack/issues/86)

### [cyberark/conjur-service-broker v1.1.5](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.1.5) (2021-03-01)

#### Fixed
- The service broker Gemfile now specifies the Ruby version so that the service
broker no longer fails to install when using a version of the Ruby Buildpack
v1.8.15 or older, due to an incompatibility issue between Ruby and Nokogiri
versions.
[cyberark/conjur-service-broker#229](https://github.com/cyberark/conjur-service-broker/issues/229)

#### Removed
- Support for Conjur Enterprise v4 has been removed. We recommend users migrate to
Dynamic Access Provider v11+ or Conjur OSS v1+.
[cyberark/conjur-service-broker#203](https://github.com/cyberark/conjur-service-broker/issues/203)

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

### [cyberark/secrets-provider-for-k8s v1.1.3](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.3) (2021-03-01)

#### Changed
- Update k8s authenticator client version to
[0.19.1](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0191---2021-02-08),
which streamlines the parsing of authentication responses, updates the
project Golang version to v1.15, and improves error messaging.

### [cyberark/secretless-broker v1.7.3](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.3) (2020-03-04)

#### Changed
- Update k8s authenticator client version to
[0.19.1](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0191---2021-02-08),
which streamlines the parsing of authentication responses, updates the
project Golang version to v1.15, and improves error messaging.

#### Fixed
- Secretless now sends a valid "SSL is not supported" response per the
PostgreSQL protocol standard when a client attempts to open an SSL connection
(i.e. when configured with SSL mode require or prefer) via the PostgreSQL
connector. When the client is configured with SSL mode prefer, the updated
response enables the client to downgrade to an insecure connection and
continue. Previously, clients sending requests using either require or
prefer SSL mode would receive a generic error from Secretless, which made it
harder to determine the root cause of the problem and broke how prefer is
expected to work.
[cyberark/secretless-broker#1377](https://github.com/cyberark/secretless-broker/issues/1377)
