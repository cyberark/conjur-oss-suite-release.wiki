# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2023-06-20

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.19.3...HEAD)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.3.0...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.6...HEAD)

### Conjur SDK

- [cyberark/conjur-cli-go @HEAD](https://github.com/cyberark/conjur-cli-go/compare/v8.0.9...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.1.1...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.11.0...HEAD)
- [cyberark/conjur-api-java v3.0.5 (2023-06-08)](https://github.com/cyberark/conjur-api-java/releases/tag/v3.0.5)
- [cyberark/conjur-api-python @HEAD](https://github.com/cyberark/conjur-api-python/compare/v0.1.0...HEAD)
- [cyberark/conjur-api-ruby v5.4.1 (2023-06-14)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.4.1)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.7...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.9...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.25.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.5.1 (2023-05-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.1)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.5.1...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.2.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.5...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.17...HEAD)

### Summon

- [cyberark/summon v0.9.6 (2023-06-14)](https://github.com/cyberark/summon/releases/tag/v0.9.6)
- [cyberark/summon-conjur v0.7.1 (2023-06-14)](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.1)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur-api-java v3.0.5](https://github.com/cyberark/conjur-api-java/releases/tag/v3.0.5) (2023-06-08)

#### Changed
- Migrate JAX-RS to latest Jakarta version
[cyberark/conjur-api-java#119](https://github.com/cyberark/conjur-api-java/issues/119)
- Avoid calling login for host
[cyberark/conjur-api-java#117](https://github.com/cyberark/conjur-api-java/pull/117)

#### Fixed
- Fix dependency information stripped from non-shaded jar
[cyberark/conjur-api-java#119](https://github.com/cyberark/conjur-api-java/issues/119)

#### Security
- Update nginx to 1.24 in Dockerfile.nginx
[cyberark/conjur-api-java#118](https://github.com/cyberark/conjur-api-java/issues/118)

### [cyberark/conjur-api-ruby v5.4.1](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.4.1) (2023-06-14)

#### Added
- Added authenticate wrapper to access unparsed response object (including headers).
[cyberark/conjur-api-ruby#213](https://github.com/cyberark/conjur-api-ruby/pull/213)
- Support Ruby v3.1 and v3.2.
[cyberark/conjur-api-ruby#220](https://github.com/cyberark/conjur-api-ruby/pull/220)

### [cyberark/secrets-provider-for-k8s v1.5.1](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.1) (2023-05-26)

#### Security
- Forced github.com/emicklei/go-restful/v3 to use v3.10.2 to remove PRISMA-2022-0227 (found in Twistlock scan)
and updated versions of gotelemetry.io/otel (to 1.16.0), github.com/stretchr/testify (to 1.8.3), and
the k8s.io libraries (to 0.27.2)
[cyberark/secrets-provider-for-k8s#526](https://github.com/cyberark/secrets-provider-for-k8s/pull/526)

### [cyberark/summon v0.9.6](https://github.com/cyberark/summon/releases/tag/v0.9.6) (2023-06-14)

#### Security
- Upgrade golang.org/x/net to v0.10.0, golang.org/x/crypto to v0.9.0,
golang.org/x/sys to v0.8.0, and Go to 1.20
[cyberark/summon#247](https://github.com/cyberark/summon/pull/247)
- Upgrade golang.org/x/net to v0.7.0 for CVE-2022-41721 and CVE-2022-41722 (not vulnerable)
[cyberark/summon#245](https://github.com/cyberark/summon/pull/245)

### [cyberark/summon-conjur v0.7.1](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.1) (2023-06-14)

#### Security
- Update golang.org/x/sys to v0.8.0, gopkg.in/yaml.v3 to v3.0.1, and Go to 1.20
in Dockerfile.text
[cyberark/summon-conjur#112](https://github.com/cyberark/summon-conjur/pull/112)
