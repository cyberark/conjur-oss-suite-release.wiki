# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-11-30

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.18.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/cyberark-conjur-cli-docker-based/compare/v6.2.8...HEAD)
- [cyberark/conjur-api-go v0.10.2 (2022-11-14)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.10.2)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.10.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/cyberark-conjur-cli/compare/v7.1.0...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.4.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack v2.2.6 (2022-11-23)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.6)
- [cyberark/conjur-service-broker v1.2.7 (2022-11-27)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.7)
- [cyberark/conjur-authn-k8s-client v0.24.0 (2022-11-23)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.24.0)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.24.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.4.5 (2022-09-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.5)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.4 (2022-11-14)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.4)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.14...HEAD)

### Summon

- [cyberark/summon v0.9.5 (2022-09-28)](https://github.com/cyberark/summon/releases/tag/v0.9.5)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur-api-go v0.10.2](https://github.com/cyberark/conjur-api-go/releases/tag/v0.10.2) (2022-11-14)

#### Fixed
- Fixed bug with CONJUR_AUTHN_JWT_HOST_ID environment variable not being read
[cyberark/conjur-api-go#136](https://github.com/cyberark/conjur-api-go/pull/136)

### [cyberark/cloudfoundry-conjur-buildpack v2.2.6](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.6) (2022-11-23)

#### Changed
- Added replace statement to prune gopkg.in/yaml.v2 v2.2.2 in favor of v2.2.8
[cyberark/cloudfoundry-conjur-buildpack#153](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/153)
- Added replace statement to prune gopkg.in/yaml.v3 v3.0.0-20200313102051-9f266ea9e77c from
dependency tree in favor of v3.0.1 [cyberark/cloudfoundry-conjur-buildpack#152](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/152)

#### Security
- Updated Summon, golang.org/x/net, and golang.org/x/text dependencies
[cyberark/cloudfoundry-conjur-buildpack#156](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/156)
- Updated tests/integration/apps/java to use Spring Framework 2.7.5
[cyberark/cloudfoundry-conjur-buildpack#155](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/155)

### [cyberark/conjur-service-broker v1.2.7](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.7) (2022-11-27)

#### Security
- Upgrade nokogiri to v1.3.9 to resolve GHSA-2qc6-mcvw-92cw
[cyberark/conjur-service-broker#296](https://github.com/cyberark/conjur-service-broker/pull/296)
- Upgrade cucumber (2.99.0 -> 7.1.0) and aruba (1.1.2 -> 2.0.0)
to resolve medium severity security issue on Snyk
[cyberark/conjur-service-broker#294](https://github.com/cyberark/conjur-service-broker/pull/294)

### [cyberark/conjur-authn-k8s-client v0.24.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.24.0) (2022-11-23)

#### Changed
- Add service account secret to Conjur Config Cluster Prep chart
[cyberark/conjur-authn-k8s-client#486](https://github.com/cyberark/conjur-authn-k8s-client/pull/486)

### [cyberark/secrets-provider-for-k8s v1.4.5](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.5) (2022-09-26)

#### Changed
- Updated Go to 1.19
[cyberark/secrets-provider-for-k8s#484](https://github.com/cyberark/secrets-provider-for-k8s/pull/484)
- Updated go.opentelmetry.io/otel to 1.10.0 and k8s.io/api, k8s.io/apimachinery,
and k8s.io/client-go to latest versions
[cyberark/secrets-provider-for-k8s#484](https://github.com/cyberark/secrets-provider-for-k8s/pull/484)

#### Security
- More replace statements for golang.org/x/crypto, gopkg.in/yaml.v2, and golang.org/x/net
[cyberark/secrets-provider-for-k8s#486](https://github.com/cyberark/secrets-provider-for-k8s/pull/486)
- Updated replace statements in go.mod to remove vulnerable versions of golang.org/x/net
[cyberark/secrets-provider-for-k8s#484](https://github.com/cyberark/secrets-provider-for-k8s/pull/484)
[cyberark/secrets-provider-for-k8s#485](https://github.com/cyberark/secrets-provider-for-k8s/pull/485)
- Updated replace statements in go.mod to remove vulnerable versions of golang.org/x/text
[cyberark/secrets-provider-for-k8s#484](https://github.com/cyberark/secrets-provider-for-k8s/pull/488)

### [cyberark/terraform-provider-conjur v0.6.4](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.4) (2022-11-14)

#### Security
- Added replaces for 2 versions of golang.org/x/crypto brought in by the terraform sdk to resolve CVE-2021-43565
[cyberark/terraform-provider-conjur#111](https://github.com/cyberark/terraform-provider-conjur/pull/111)
- Upgraded to Go 1.19 [cyberark/terraform-provider-conjur#110](https://github.com/cyberark/terraform-provider-conjur/pull/110)
- Forced golang.org/x/net to use v0.0.0-20220923203811-8be639271d50 to resolve CVE-2022-27664
[cyberark/terraform-provider-conjur#109](https://github.com/cyberark/terraform-provider-conjur/pull/109)

### [cyberark/summon v0.9.5](https://github.com/cyberark/summon/releases/tag/v0.9.5) (2022-09-28)

#### Changed
- Upgraded example Dockerfile to use python:3.11
[cyberark/summon#243](https://github.com/cyberark/summon/pull/243)
- Upgrade Go to 1.19
[cyberark/summon#240](https://github.com/cyberark/summon/pull/240)

#### Security
- Force golang.org/x/text to use v0.3.8
[cyberark/summon#241](https://github.com/cyberark/summon/pull/241)
- Update aruba (0.6.2 -> 2.0.0), cucumber (2.0.0 -> 7.1.0) and other necessary
dependencies in acceptance/Gemfile.lock
[cyberark/summon#239](https://github.com/cyberark/summon/pull/239)
- Update golang.org/x/net to v0.0.0-20220923203811-8be639271d50
[cyberark/summon#240](https://github.com/cyberark/summon/pull/240)
