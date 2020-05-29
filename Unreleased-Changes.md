# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2020-05-29

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.5.1 (2020-03-25)](https://github.com/cyberark/conjur/releases/tag/v1.5.1)
- [cyberark/conjur v1.6.0 (2020-04-14)](https://github.com/cyberark/conjur/releases/tag/v1.6.0)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.6.0...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v1.3.8...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.2...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v1.4.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.6.0...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.0.5...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.1...HEAD)

### Platform Integrations

- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.18.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.0.0 (2020-05-19)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.0.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.0.0...HEAD)
- [cyberark/conjur-service-broker v1.1.2 (2020-05-15)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.1.2)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.1.2...HEAD)
- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.1.3...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.1...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v2.0.2...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.6.0 (2020-05-04)](https://github.com/cyberark/secretless-broker/releases/tag/v1.6.0)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.6.0...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.1...HEAD)
- [cyberark/summon-aws-secrets @HEAD](https://github.com/cyberark/summon-aws-secrets/compare/v0.3.0...HEAD)
- [cyberark/summon-chefapi @HEAD](https://github.com/cyberark/summon-chefapi/compare/v0.1.1...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.3...HEAD)
- [cyberark/summon-keyring @HEAD](https://github.com/cyberark/summon-keyring/compare/v0.2.1...HEAD)
- [cyberark/summon-s3 @HEAD](https://github.com/cyberark/summon-s3/compare/v0.2.0...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.5.1](https://github.com/cyberark/conjur/releases/tag/v1.5.1) (2020-03-25)

#### Fixed
- Status page details section now displays the Conjur version number
[cyberark/conjur#1438](https://github.com/cyberark/conjur/issues/1438).

### [cyberark/conjur v1.6.0](https://github.com/cyberark/conjur/releases/tag/v1.6.0) (2020-04-14)

#### Changed
- Use Ubuntu 18.04 LTS as the base image for Conjur to continue using Ruby 2.5
([cyberark/conjur#1456](https://github.com/cyberark/conjur/issues/1456)).
- Conjur image now performs a dist-upgrade as the first image build step to
ensure the image includes all available vulnerability fixes in the base OS.
- Upgrade from Rails 4 to Rails 5

### [cyberark/secrets-provider-for-k8s v1.0.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.0.0) (2020-05-19)

#### Changed
- Bumped the authn-k8s client version to 0.16.1
[cyberark/conjur-authn-k8s-client#70](https://github.com/cyberark/conjur-authn-k8s-client/issues/70)

#### Fixed
- Fixed issue with providing complex Conjur secrets. The secrets-provider
now updates k8s secrets using update instead of patch so the service-account
needs to have that permission [cyberark/secrets-provider-for-k8s#79](https://github.com/cyberark/secrets-provider-for-k8s/issues/79)

### [cyberark/conjur-service-broker v1.1.2](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.1.2) (2020-05-15)

#### Security
- Removed unused development and test gems from main image ([#159](https://github.com/cyberark/conjur-service-broker/issues/159))
- Removed unused development and test gems from ZIP artifact ([#167](https://github.com/cyberark/conjur-service-broker/issues/167))

### [cyberark/secretless-broker v1.6.0](https://github.com/cyberark/secretless-broker/releases/tag/v1.6.0) (2020-05-04)

#### Added
- Support for a SECRETLESS_HTTP_CA_BUNDLE environment variable that specifies
the path to a CA cert bundle and enables users to configure Secretless with
additional CA certificates for server cert verification when using HTTP
connectors.
[PR #1180](https://github.com/cyberark/secretless-broker/pull/1180)
- TLS support for the Secretless-to-server connections of the MSSQL connector.
This is the recommended way to secure this connection and achieves feature
parity with other TLS connectors.
[#1163](https://github.com/cyberark/secretless-broker/issues/1163),
[#1164](https://github.com/cyberark/secretless-broker/issues/1164),
[#1165](https://github.com/cyberark/secretless-broker/issues/1165)
- MSSQL connector supports SSL host name verification with verify-full SSL
mode. Also adds optional sslhost configuration parameter that is compared to
the server's certificate SAN.
[#1199](https://github.com/cyberark/secretless-broker/issues/1199)

#### Fixed
- PostgreSQL connector log messages were updated to improve formatting, fixing
a previous issue where the log messages were improperly formatted and were
garbled in the logs. [PR #1192](https://github.com/cyberark/secretless-broker/pull/1192)

#### Security
- TCP connectors all automatically zeroize the connection credentials in memory
after successfully opening a connection; previously, credentials were only
zeroized in memory on error. [#1188](https://github.com/cyberark/secretless-broker/issues/1188)
