# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-12-17

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.14.2 (2021-12-13)](https://github.com/cyberark/conjur/releases/tag/v1.14.2)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.2.0...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.5...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.1.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.8.0...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v7.0.1...HEAD)
- [cyberark/conjur-api-ruby v5.3.6 (2021-12-09)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.6...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.1...HEAD)
- [cyberark/conjur-service-broker v1.2.2 (2021-11-03)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.2)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.2...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.22.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.2.0 (2021-11-30)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.2.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.2.0...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.2...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.8...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.0...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.6.0...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.14.2](https://github.com/cyberark/conjur/releases/tag/v1.14.2) (2021-12-13)

#### Changed
- Failed Login now writes the error code in the log
[#2424](https://github.com/cyberark/conjur/pull/2424)
- Bump cyberark base images from 1.0.5 to 1.0.6
[#2420](https://github.com/cyberark/conjur/pull/2420)
- Bump cyberark base images from 1.0.4 to 1.0.5
[#2418](https://github.com/cyberark/conjur/pull/2418)

#### Fixed
- Return 401 instead of 500 for invalid basic auth header.
[#1990](https://github.com/cyberark/conjur/issues/1990)
- Added check to stop hosts from setting passwords
[#1920](https://github/cyberark/conjur/issues/1920)

#### Security
- Bump gems related to openid_connect stack for improving the certificate
validation procedure during the OIDC keys discovery process
[cyberark/ONYX-13304](https://ca-il-jira.il.cyber-ark.com:8443/browse/ONYX-13304)

### [cyberark/conjur-api-ruby v5.3.6](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6) (2021-12-09)

#### Changed
- Support ruby-3.0.2.
[cyberark/conjur-api-ruby#197](https://github.com/cyberark/conjur-api-ruby/pull/197)

### [cyberark/conjur-service-broker v1.2.2](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.2) (2021-11-03)

#### Security
- Updated Nokogiri to 1.12.5-x86_64-darwin to resolve
[CVE-2021-41098](https://github.com/advisories/GHSA-2rr5-8q37-2w7h)
[cyberark/conjur-service-broker#257](https://github.com/cyberark/conjur-service-broker/pull/257)

### [cyberark/secrets-provider-for-k8s v1.2.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.2.0) (2021-11-30)

#### Added
- Adds validation for output filepaths and names in Push-to-File, requiring
valid Linux filenames that are unique across all secret groups.
[cyberark/secrets-provider-for-k8s#386](https://github.com/cyberark/secrets-provider-for-k8s/pull/386)
- Adds support for Push-to-File annotation conjur.org/conjur-secrets-policy-path.{secret-group}.
[cyberark/secrets-provider-for-k8s#392](https://github.com/cyberark/secrets-provider-for-k8s/pull/392)

#### Changed
- Push-to-File supports more intuitive output filepaths. Filepaths are
no longer required to contain the hard-coded mount path /conjur/secrets, and
can specify intermediate directories.
[cyberark/secrets-provider-for-k8s#381](https://github.com/cyberark/secrets-provider-for-k8s/pull/381)
