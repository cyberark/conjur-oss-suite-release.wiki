# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2023-04-19

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.19.2...HEAD)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.3.0...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.6 (2023-03-09)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.6)

### Conjur SDK

- [cyberark/conjur-cli-go v8.0.5 (2023-03-24)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.5)
- [cyberark/conjur-cli-go v8.0.6 (2023-04-17)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.6)
- [cyberark/conjur-cli-go v8.0.7 (2023-04-18)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.7)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.11.0...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.4.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.7...HEAD)
- [cyberark/conjur-service-broker v1.2.9 (2023-04-10)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.9)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.24.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.4.6 (2023-01-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.6)
- [cyberark/secrets-provider-for-k8s v1.5.0 (2023-04-12)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.5.0...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.5...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.16 (2022-12-27)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.16)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.16...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.5...HEAD)
- [cyberark/summon-conjur v0.7.0 (2023-03-10)](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.0)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur-oss-helm-chart v2.0.6](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.6) (2023-03-09)

#### Changed
- Updated notices to use Conjur CLI v8.0.
[cyberark/conjur-oss-helm-chart#179](https://github.com/cyberark/conjur-oss-helm-chart/pull/179)

### [cyberark/conjur-cli-go v8.0.5](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.5) (2023-03-24)

#### Changed
- OIDC login now supports a custom redirect URL port
[cyberark/conjur-cli-go#117](https://github.com/cyberark/conjur-cli-go/pull/117)

#### Fixed
- Reject OIDC login if configured port is in use
[cyberark/conjur-cli-go#117](https://github.com/cyberark/conjur-cli-go/pull/117)

### [cyberark/conjur-cli-go v8.0.6](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.6) (2023-04-17)

#### Fixed
- Improved error message when using self-signed certificates
[cyberark/conjur-cli-go#119](https://github.com/cyberark/conjur-cli-go/pull/119)
- Fix double prompt in Windows
[cyberark/conjur-cli-go#120](https://github.com/cyberark/conjur-cli-go/pull/120)

### [cyberark/conjur-cli-go v8.0.7](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.7) (2023-04-18)

#### Fixed
- Fixed not using hosts file on Windows
[cyberark/conjur-cli-go#121](https://github.com/cyberark/conjur-cli-go/pull/121)

### [cyberark/conjur-service-broker v1.2.9](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.9) (2023-04-10)

#### Security
- Update rack in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 2.2.6.4 to address CVE-2023-27539,
and activesupport in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 6.1.7.3 for CVE-2023-28120 (not vulnerable)
[cyberark/conjur-service-broker#323](https://github.com/cyberark/conjur-service-broker/pull/323)
- Update rack in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 2.2.6.3
for CVE-2023-27630 (not vulnerable)
[cyberark/conjur-service-broker#320](https://github.com/cyberark/conjur-service-broker/pull/320)

### [cyberark/secrets-provider-for-k8s v1.4.6](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.6) (2023-01-26)

#### Security
- Updated replace statements in go.mod to remove vulnerable versions of golang.org/x/net
[cyberark/secrets-provider-for-k8s#496](https://github.com/cyberark/secrets-provider-for-k8s/pull/496)

### [cyberark/secrets-provider-for-k8s v1.5.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.0) (2023-04-12)

#### Added
- Convert cmd/secrets-provider to unit testable entrypoint package.
[cyberark/secrets-provider-for-k8s#507](https://github.com/cyberark/secrets-provider-for-k8s/pull/507)
- Adds support for binary secret values and values with special characters.
[cyberark/secrets-provider-for-k8s#500](https://github.com/cyberark/secrets-provider-for-k8s/pull/500)
- Adds support for content-type annotation and base64 secrets decoding feature.
[cyberark/secrets-provider-for-k8s#508](https://github.com/cyberark/secrets-provider-for-k8s/pull/508)
[cyberark/secrets-provider-for-k8s#511](https://github.com/cyberark/secrets-provider-for-k8s/pull/511)
[cyberark/secrets-provider-for-k8s#513](https://github.com/cyberark/secrets-provider-for-k8s/pull/513)
[cyberark/secrets-provider-for-k8s#512](https://github.com/cyberark/secrets-provider-for-k8s/pull/512)
[cyberark/secrets-provider-for-k8s#509](https://github.com/cyberark/secrets-provider-for-k8s/pull/509)
[cyberark/secrets-provider-for-k8s#504](https://github.com/cyberark/secrets-provider-for-k8s/pull/504)
[cyberark/secrets-provider-for-k8s#506](https://github.com/cyberark/secrets-provider-for-k8s/pull/506)
- Use Conjur CLI v8.0.
[cyberark/secrets-provider-for-k8s#505](https://github.com/cyberark/secrets-provider-for-k8s/pull/505)
- Add ImagePullSecret to Helm deployment.
[cyberark/secrets-provider-for-k8s#503](https://github.com/cyberark/secrets-provider-for-k8s/pull/503)

### [cyberark/secretless-broker v1.7.16](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.16) (2022-12-27)

#### Security
- Updated direct dependencies in bin/juxtaposer/go.mod and go.mod and add replace statements
for known vulnerable third-party versions.
[cyberark/secretless-broker#1479](https://github.com/cyberark/secretless-broker/pull/1479)]
- Upgrade golang.org/x/text and golange.org/x/net to reolve CVE-2022-32149
and CVE-2022-27664
[cyberark/secretless-broker#1478](https://github.com/cyberark/secretless-broker/pull/1478)
- Upgrade website Dockerfiles to Ruby 3 to resolve CVE-2022-0778.
[cyberark/secretless-broker#1475](https://github.com/cyberark/secretless-broker/pull/1475)
- Update go-mssqldb submodule to resolve CVE-2022-41717 and CVE-2022-41721
[cyberark/secretless-broker#1483](https://github.com/cyberark/secretless-broker/pull/1483)

### [cyberark/summon-conjur v0.7.0](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.0) (2023-03-10)

#### Added
- Added support for Conjur's OIDC and LDAP authenticators
[cyberark/summon-conjur#108](https://github.com/cyberark/summon-conjur/pull/108)

#### Changed
- Updated Golang to 1.19
[cyberark/summon-conjur#108](https://github.com/cyberark/summon-conjur/pull/108)

#### Removed
- Removed support for Conjur v4
[cyberark/summon-conjur#108](https://github.com/cyberark/summon-conjur/pull/108)

#### Security
- Update golang.org/x/sys to v0.1.0 for CVE-2022-29526 (not vulnerable)
[cyberark/summon-conjur#110](https://github.com/cyberark/summon-conjur/pull/110)
