# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-04-11

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.17.3 (2022-04-04)](https://github.com/cyberark/conjur/releases/tag/v1.17.3)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.17.3...HEAD)
- [cyberark/conjur-openapi-spec v5.3.0 (2021-12-22)](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.3.0)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli v6.2.6 (2022-01-31)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.6)
- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/cyberark-conjur-cli-docker-based/compare/v6.2.6...HEAD)
- [cyberark/conjur-api-dotnet v2.1.1 (2022-03-14)](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.1.1)
- [cyberark/conjur-api-go v0.8.1 (2021-12-16)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.1)
- [cyberark/conjur-api-go v0.9.0 (2022-02-20)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.9.0)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.9.0...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/cyberark-conjur-cli/compare/v7.1.0...HEAD)
- [cyberark/conjur-api-ruby v5.3.6 (2021-12-09)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6)
- [cyberark/conjur-api-ruby v5.3.7 (2021-12-28)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.7)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.7...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack v2.2.2 (2022-01-03)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.2)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.3...HEAD)
- [cyberark/conjur-authn-k8s-client v0.23.0 (2022-01-14)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.0)
- [cyberark/conjur-authn-k8s-client v0.23.1 (2022-02-11)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.1)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.23.1...HEAD)
- [cyberark/secrets-provider-for-k8s v1.4.0 (2022-02-15)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.4.0...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.2...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.9 (2022-01-14)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.9)
- [cyberark/secretless-broker v1.7.10 (2022-02-15)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.10)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.10...HEAD)

### Summon

- [cyberark/summon v0.9.1 (2021-12-22)](https://github.com/cyberark/summon/releases/tag/v0.9.1)
- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.1...HEAD)
- [cyberark/summon-conjur v0.6.1 (2021-12-31)](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.1)
- [cyberark/summon-conjur v0.6.2 (2022-02-25)](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.2)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.6.2...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.17.3](https://github.com/cyberark/conjur/releases/tag/v1.17.3) (2022-04-04)

#### Changed
- Fixed issue where an invalid content type sent by our .NET SDK was causing
Conjur to error - but this wasn't the case before the Ruby 3 upgrade
[#2525](https://github.com/cyberark/conjur/pull/2525)
- Verify non user or host resources do not have credentials.

#### Security
- Updated KubeClient to 4.9.3 to resolve CVE-2022-0759
[cyberark/conjur#2527](https://github.com/cyberark/conjur/pull/2527)

### [cyberark/conjur-openapi-spec v5.3.0](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.3.0) (2021-12-22)

#### Added
- Add new route for enabling authenticator with default service
[cyberark/conjur-openapi-spec#215](https://github.com/cyberark/conjur-openapi-spec/pull/215)

### [cyberark/conjur-cli v6.2.6](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.6) (2022-01-31)

#### Changed
- Allow activesupport >=6 as a dependency for ruby-3.0.2.
[cyberark/conjur-cli#339](https://github.com/cyberark/conjur-cli/pull/339)
- Add Ruby 3 tests in CI.
- Set Ruby 3 as default.
[cyberark/conjur-cli#344](https://github.com/cyberark/conjur-cli/pull/344)
- Bump conjur-api-ruby gem.
- Bump rake gem.

### [cyberark/conjur-api-dotnet v2.1.1](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.1.1) (2022-03-14)

#### Fixed
- Fix mime type "text/plain"
[cyberark/conjur-api-dotnet#82](https://github.com/cyberark/conjur-api-dotnet/pull/82)

### [cyberark/conjur-api-go v0.8.1](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.1) (2021-12-16)

#### Changed
- Update Golang version to 1.17
[cyberark/conjur-api-go#121](https://github.com/cyberark/conjur-api-go/pull/121)
- Update Golang version to 1.16.
[cyberark/conjur-api-go#117](https://github.com/cyberark/conjur-api-go/pull/117)

### [cyberark/conjur-api-go v0.9.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.9.0) (2022-02-20)

#### Added
- New CONJUR_AUTHN_JWT_SERVICE_ID & JWT_TOKEN_PATH environment variables as configuration to support authn-jwt
[cyberark/conjur-api-go#124](https://github.com/cyberark/conjur-api-go/pull/124)

#### Changed
- Update Dockerfile to use Go 1.17 base image
[cyberark/conjur-api-go#126](https://github.com/cyberark/conjur-api-go/pull/126)

### [cyberark/conjur-api-ruby v5.3.6](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6) (2021-12-09)

#### Changed
- Support ruby-3.0.2.
[cyberark/conjur-api-ruby#197](https://github.com/cyberark/conjur-api-ruby/pull/197)

### [cyberark/conjur-api-ruby v5.3.7](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.7) (2021-12-28)

#### Changed
- Change addressable gem dependency.
[cyberark/conjur-api-ruby#199](https://github.com/cyberark/conjur-api-ruby/pull/199)
- Update to use automated release process

### [cyberark/cloudfoundry-conjur-buildpack v2.2.2](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.2) (2022-01-03)

#### Changed
- Updated conjur-api-go to version 0.8.1
[cyberark/cloudfoundry-conjur-buildpack#131](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/131)

### [cyberark/conjur-authn-k8s-client v0.23.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.0) (2022-01-14)

#### Added
- Add support for tracing with OpenTelemetry. This adds a new function to the authenticator, AuthenticateWithContext. The existing funtion, Authenticate() is deprecated and will be removed in a future upddate. [cyberark/conjur-authn-k8s-client#423](https://github.com/cyberark/conjur-authn-k8s-client/pull/423)
- Add support for Authn-JWT flow. [cyberark/conjur-authn-k8s-client#426](https://github.com/cyberark/conjur-authn-k8s-client/pull/426)
- Add support for configuration via Pod Annotations. [[cyberark/conjur-authn-k8s-client#407](https://github.com/cyberark/conjur-authn-k8s-client/pull/407)

#### Changed
- The project Golang version is updated from the end-of-life v1.15 to version v1.17.
[cyberark/conjur-authn-k8s-client#416](https://github.com/cyberark/conjur-authn-k8s-client/pull/416)
[cyberark/conjur-authn-k8s-client#424](https://github.com/cyberark/conjur-authn-k8s-client/pull/424)
- Reduced default timeout for waitForFile from 1s to 50ms. [cyberark/conjur-authn-k8s-client#423](https://github.com/cyberark/conjur-authn-k8s-client/pull/423)
- Instead of getting K8s config object now you get Config Interface using NewConfigFromEnv() and ConfigFromEnv().
This is a breaking change for software that leverages the github.com/cyberark/conjur-authn-k8s-client/pkg/authenticator
Go package (e.g. Secretless and Secrets Provider for Kubernetes).
[cyberark/conjur-authn-k8s-client#425](https://github.com/cyberark/conjur-authn-k8s-client/pull/425)
- Instead of getting K8s authenticator object now you get Authenticator Interface using NewAuthenticator() and NewAuthenticatorWithAccessToken(). [cyberark/conjur-authn-k8s-client#425](https://github.com/cyberark/conjur-authn-k8s-client/pull/425)

#### Fixed
- Allows the Conjur certificate path in the conjur-config-cluster-prep Helm chart to be set to
any user specified directory. [cyberark/conjur-authn-k8s-client#434](https://github.com/cyberark/conjur-authn-k8s-client/pull/434)

### [cyberark/conjur-authn-k8s-client v0.23.1](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.1) (2022-02-11)

#### Added
- Authenticator client logs request IP address after login error.
[cyberark/conjur-authn-k8s-client#439](https://github.com/cyberark/conjur-authn-k8s-client/pull/439)

#### Changed
- If Cluster Prep Helm chart value authnK8s.clusterRole.create or
authnK8s.serviceAccount.create is false, their corresponding name is no
longer required, as these objects are not required for Authn-JWT.
[cyberark/conjur-authn-k8s-client#445](https://github.com/cyberark/conjur-authn-k8s-client/pull/445)
[cyberark/conjur-authn-k8s-client#452](https://github.com/cyberark/conjur-authn-k8s-client/pull/452)

#### Fixed
- Fixes bug in Namespace Prep Helm chart's conjur_connect_configmap.yaml,
which silently accepted missing values from the referenced Golden ConfigMap.
[cyberark/conjur-authn-k8s-client#447](https://github.com/cyberark/conjur-authn-k8s-client/pull/447)

### [cyberark/secrets-provider-for-k8s v1.4.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.0) (2022-02-15)

#### Added
- Adds support for Secrets Provider secrets rotation feature, Community release.
[cyberark/secrets-provider-for-k8s#426](https://github.com/cyberark/secrets-provider-for-k8s/pull/426)
[cyberark/secrets-provider-for-k8s#432](https://github.com/cyberark/secrets-provider-for-k8s/pull/432)
- Adds support for Authn-JWT.
[cyberark/secrets-provider-for-k8s#431](https://github.com/cyberark/secrets-provider-for-k8s/pull/431)
[cyberark/secrets-provider-for-k8s#433](https://github.com/cyberark/secrets-provider-for-k8s/pull/433)

### [cyberark/secretless-broker v1.7.9](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.9) (2022-01-14)

#### Changed
- Use latest version of conjur-authn-k8s-client which supports JWT loging and tracing.
[cyberark/secretless-broker#1446](https://github.com/cyberark/secretless-broker/pull/1446)

### [cyberark/secretless-broker v1.7.10](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.10) (2022-02-15)

#### Fixed
- Postgres connector has been updated to propagate client options through Secretless to target server.
[cyberark/secretless-broker#1444](https://github.com/cyberark/secretless-broker/pull/1444)

#### Security
- Updated github.com/containerd/containerd to resolve GHSA-5j5w-g665-5m35
[cyberark/secretless-broker#1450](https://github.com/cyberark/secretless-broker/pull/1450)

### [cyberark/summon v0.9.1](https://github.com/cyberark/summon/releases/tag/v0.9.1) (2021-12-22)

#### Changed
- Update go to 1.17 & switch to github.com/urfave/cli
from github.com/codegangsta/cli
[cyberark/summon#226](https://github.com/cyberark/summon/pull/226)

### [cyberark/summon-conjur v0.6.1](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.1) (2021-12-31)

#### Changed
- Updated Golang to 1.17 and the Conjur API to 0.8.1
[cyberark/summon-#96](https://github.com/cyberark/summon-conjur/pull/96/)

### [cyberark/summon-conjur v0.6.2](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.2) (2022-02-25)

#### Changed
- Updated Conjur API to 0.9.0 to support authn-JWT
[cyberark/summon-conjur#99](https://github.com/cyberark/summon-conjur/pull/99/)
