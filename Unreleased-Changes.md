# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2023-06-29

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.19.5 (2023-06-29)](https://github.com/cyberark/conjur/releases/tag/v1.19.5)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.3.0...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.6...HEAD)

### Conjur SDK

- [cyberark/conjur-cli-go v8.0.10 (2023-06-29)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.10)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.1.1...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.11.0...HEAD)
- [cyberark/conjur-api-java v3.0.5 (2023-06-08)](https://github.com/cyberark/conjur-api-java/releases/tag/v3.0.5)
- [cyberark/conjur-api-python @HEAD](https://github.com/cyberark/conjur-api-python/compare/v0.1.0...HEAD)
- [cyberark/conjur-api-ruby v5.4.1 (2023-06-14)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.4.1)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack v2.2.8 (2023-06-21)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.8)
- [cyberark/conjur-service-broker v1.2.10 (2023-06-21)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.10)
- [cyberark/conjur-authn-k8s-client v0.25.1 (2023-06-12)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.25.1)
- [cyberark/secrets-provider-for-k8s v1.5.1 (2023-05-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.1)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.5.1...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.2.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.6 (2023-06-21)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.6)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.17...HEAD)

### Summon

- [cyberark/summon v0.9.6 (2023-06-14)](https://github.com/cyberark/summon/releases/tag/v0.9.6)
- [cyberark/summon-conjur v0.7.1 (2023-06-14)](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.1)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.19.5](https://github.com/cyberark/conjur/releases/tag/v1.19.5) (2023-06-29)

#### Changed
- OIDC tokens will now have a default ttl of 60 mins
[cyberark/conjur#2800](https://github.com/cyberark/conjur/pull/2800)

#### Fixed
- AuthnJWT now supports claims that include hyphens and inline namespaces.
[cyberark/conjur#2792](https://github.com/cyberark/conjur/pull/2792)
- Authn-IAM now uses the host in the signed headers to determine which STS endpoint
(global or regional) to use for validation.

#### Security
- Update bundler to 2.2.33 to remove CVE-2021-43809
[cyberark/conjur#2804](https://github.com/cyberark/conjur/pull/2804/files)

### [cyberark/conjur-cli-go v8.0.10](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.10) (2023-06-29)

#### Fixed
- Fixed missing example commands in help output
[cyberark/conjur-cli-go#134](https://github.com/cyberark/conjur-cli-go/pull/134)

#### Security
- Upgrade golang.org/x/net to v0.10.0
[cyberark/conjur-cli-go#139](https://github.com/cyberark/conjur-cli-go/pull/139)
- Upgrade golang.org/x/net to v0.10.0, golang.org/x/crypto to v0.9.0,
golang.org/x/sys to v0.8.0, golang.org/x/text to v0.9.0, and Go to 1.20
[cyberark/conjur-cli-go#138](https://github.com/cyberark/conjur-cli-go/pull/138)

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

### [cyberark/cloudfoundry-conjur-buildpack v2.2.8](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.8) (2023-06-21)

#### Security
- Upgrade golang.org/x/net to v0.10.0, golang.org/x/text to v0.9.0, golang.org/x/sys to v0.8.0, rack to 3.0.1,
spring-boot to 3.0.6, and java to 17
[cyberark/cloudfoundry-conjur-buildpack#172](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/172)
- Update ruby in ci/parse-changelog.sh from 2.5 to 3.1
[cyberark/cloudfoundry-conjur-buildpack#170](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/170)

### [cyberark/conjur-service-broker v1.2.10](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.10) (2023-06-21)

#### Security
- Upgrade ruby to 3.2, Go image to 1.20-alpine, and golang.org/x/sys to v0.8.0
[cyberark/conjur-service-broker#331](https://github.com/cyberark/conjur-service-broker/pull/331)
- Update nokogiri to 1.14.3 to address [https://github.com/sparklemotion/nokogiri/security/advisories/GHSA-pxvg-2qj5-37jq](https://github.com/sparklemotion/nokogiri/security/advisories/GHSA-pxvg-2qj5-37jq)
[cyberark/conjur-service-broker#326](https://github.com/cyberark/conjur-service-broker/pull/326)

### [cyberark/conjur-authn-k8s-client v0.25.1](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.25.1) (2023-06-12)

#### Security
- Upgrade Dockerfile base images to golang:1.20 and golang.org/x/sys dependency to 0.8.0
[cyberark/conjur-authn-k8s-client#516](https://github.com/cyberark/conjur-authn-k8s-client/pull/516)
- Update ruby fom 2.5 to 3.1 in bin/parse-changelog.sh
[cyberark/conjur-authn-k8s-client#514](https://github.com/cyberark/conjur-authn-k8s-client/pull/514)
- Upgrade container security settings
[cyberark/conjur-authn-k8s-client#518](https://github.com/cyberark/conjur-authn-k8s-client/pull/518)

### [cyberark/secrets-provider-for-k8s v1.5.1](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.1) (2023-05-26)

#### Security
- Forced github.com/emicklei/go-restful/v3 to use v3.10.2 to remove PRISMA-2022-0227 (found in Twistlock scan)
and updated versions of gotelemetry.io/otel (to 1.16.0), github.com/stretchr/testify (to 1.8.3), and
the k8s.io libraries (to 0.27.2)
[cyberark/secrets-provider-for-k8s#526](https://github.com/cyberark/secrets-provider-for-k8s/pull/526)

### [cyberark/terraform-provider-conjur v0.6.6](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.6) (2023-06-21)

#### Security
- Updated golang.org/x/sys to v0.8.0 and golang.org/x/text to v0.9.0
[cyberark/terraform-provider-conjur#123](https://github.com/cyberark/terraform-provider-conjur/pull/123)
- Updated golang.org/x/net to v0.7.0 for CVE-2022-41721 and CVE-2022-41723, and
golang.org/x/text to v0.3.8 for CVE_2022-32149
[cyberark/terraform-provider-conjur#117](https://github.com/cyberark/terraform-provider-conjur/pull/117)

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
