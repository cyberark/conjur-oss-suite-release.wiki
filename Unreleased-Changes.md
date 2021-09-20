# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-09-20

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.13.1 (2021-09-13)](https://github.com/cyberark/conjur/releases/tag/v1.13.1)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.13.1...HEAD)
- [cyberark/conjur-openapi-spec v5.2.0 (2021-09-08)](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.2.0)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-api-dotnet v2.1.0 (2021-09-08)](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.1.0)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.1.0...HEAD)
- [cyberark/conjur-api-go v0.8.0 (2021-09-10)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.0)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v7.0.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.5...HEAD)

### Platform Integrations

- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.1...HEAD)
- [cyberark/conjur-authn-k8s-client v0.22.0 (2021-09-17)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.22.0)
- [cyberark/secrets-provider-for-k8s v1.1.5 (2021-08-13)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.5)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.5...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.1 (2021-09-02)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.1)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.2...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.6 (2021-09-10)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.6)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.6...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.0...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.13.1](https://github.com/cyberark/conjur/releases/tag/v1.13.1) (2021-09-13)

#### Changed
- OIDC based authenticators no longer return Bad Gateway and Gateway Timeout http error codes.
Unauthorised is returned instead.
[cyberark/conjur#2360](https://github.com/cyberark/conjur/pull/2360)

#### Fixed
- Fix bug of cache not working in authn jwt. [cyberark/conjur#2353](https://github.com/cyberark/conjur/pull/2353)
- Fix bug authn-jwt now appears in installed authenticators list of authenticators endpoint output. [cyberark/conjur#2365](https://github.com/cyberark/conjur/pull/2365)

### [cyberark/conjur-openapi-spec v5.2.0](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.2.0) (2021-09-08)

#### Added
- New JWT authenticator endpoints have been added to the spec.
[cyberark/conjur-openapi-spec#193](https://github.com/cyberark/conjur-openapi-spec/pull/193)

#### Changed
- Consolidate bin/integration_test and bin/test_enterprise into bin/test_integration.
Renamed bin/api_test to bin/test_api_contract and bin/start to bin/dev to maintain
repository- and company-wide script convention.
[cyberark/conjur-openapi-spec#166](https://github.com/cyberark/conjur-openapi-spec/issues/166)
- Remove Bad Gateway error code from authn-oidc error codes following [cyberark/conjur#2360](https://github.com/cyberark/conjur/pull/2360)
[cyberark/conjur-openapi-spec#204](https://github.com/cyberark/conjur-openapi-spec/pull/204)

#### Fixed
- Request body details for secret creation so all clients can properly set secrets. This changes
the MIME type of the request body to application/octet-stream in place of text plain,
allowing for proper binary secrets in clients (format: binary is broken in some clients).
[cyberark/conjur-openapi-spec#187](https://github.com/cyberark/conjur-openapi-spec/pull/187)
- Authentication methods not requiring any API authentication (conjurAuth, basicAuth, etc) now
specify an empty list as the security field ensuring utilities dont assume all authentication
types are valid.
[cyberark/conjur-openapi-spec#196](https://github.com/cyberark/conjur-openapi-spec/pull/196)

### [cyberark/conjur-api-dotnet v2.1.0](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.1.0) (2021-09-08)

#### Added
- Add parameter to the function Policy::LoadPolicy() to allow a different load method other than POST. POST being the default value. Currently Conjur supports POST, PUT and PATCH

### [cyberark/conjur-api-go v0.8.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.0) (2021-09-10)

#### Added
- New check in RetrieveBatchSecretSafe method which will return an error if the Content-Type header
is not set in the response (this indicates Conjur is out of date with the client).
[cyberark/conjur-api-go#104](https://github.com/cyberark/conjur-api-go/issues/104)

#### Changed
- RetrieveBatchSecretsSafe method is updated to use the Accept-Encoding header
instead of Accept, consistent with [recent updates on the Conjur server](https://github.com/cyberark/conjur/pull/2065).
[cyberark/conjur-api-go#99](https://github.com/cyberark/conjur-api-go/issues/99)

### [cyberark/conjur-authn-k8s-client v0.22.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.22.0) (2021-09-17)

#### Added
- Introduces the conjur-config-cluster-prep.yaml and conjur-config-namespace-prep.yaml raw Kubernetes manifests generated from their corresponding Helm charts. These manifests provide an alternative method of configuring a Kubernetes cluster for the deployment of Conjur-authenticated applications for users unable to use  Helm in their environment.
[cyberark/conjur-authn-k8s-client#338](https://github.com/cyberark/conjur-authn-k8s-client/issues/338)
- Added user-configurable Helm values for the names of resources created by the conjur-config-namespace-prep Helm chart
[cyberark/conjur-authn-k8s-client#383](https://github.com/cyberark/conjur-authn-k8s-client/issues/383)

#### Security
- Upgrades Openssl in Alpine to resolve CVE-2021-3711.
[cyberark/conjur-authn-k8s-client#392](https://github.com/cyberark/conjur-authn-k8s-client/issues/392)
- Upgrades Alpine to v3.14 to resolve CVE-2021-36159.
[cyberark/conjur-authn-k8s-client#374](https://github.com/cyberark/conjur-authn-k8s-client/issues/374)

### [cyberark/secrets-provider-for-k8s v1.1.5](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.5) (2021-08-13)

#### Added
- Adds Helm chart option to use an independently installed Conjur Connect
ConfigMap instead of configuring Conjur connection parameters via environment
variables.
[cyberark/secrets-provider-for-k8s#349](https://github.com/cyberark/secrets-provider-for-k8s/pull/349)
- Adds Helm chart option to explicitly set the Secrets Provider Job name.
[cyberark/secrets-provider-for-k8s#352](https://github.com/cyberark/secrets-provider-for-k8s/pull/352)

#### Security
- Upgrades base Alpine image used for Secrets Provider container image to
v3.14 to resolve CVE-2021-36159.
[cyberark/secrets-provider-for-k8s#354](https://github.com/cyberark/secrets-provider-for-k8s/pull/354)

### [cyberark/terraform-provider-conjur v0.6.1](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.1) (2021-09-02)

#### Changed
- Archive format changed to support publishing to registry.terraform.io

### [cyberark/secretless-broker v1.7.6](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.6) (2021-09-10)

#### Added
- Secretless and secretless-redhat containers now use Alpine 3.14 as their base
image. [PR cyberark/secretless-broker#1423](https://github.com/cyberark/secretless-broker/pull/1423)
