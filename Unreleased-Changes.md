# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2020-06-19

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.5.1 (2020-03-25)](https://github.com/cyberark/conjur/releases/tag/v1.5.1)
- [cyberark/conjur v1.6.0 (2020-04-14)](https://github.com/cyberark/conjur/releases/tag/v1.6.0)
- [cyberark/conjur v1.7.0 (2020-05-29)](https://github.com/cyberark/conjur/releases/tag/v1.7.0)
- [cyberark/conjur v1.7.1 (2020-06-03)](https://github.com/cyberark/conjur/releases/tag/v1.7.1)
- [cyberark/conjur v1.7.2 (2020-06-08)](https://github.com/cyberark/conjur/releases/tag/v1.7.2)
- [cyberark/conjur v1.7.3 (2020-06-11)](https://github.com/cyberark/conjur/releases/tag/v1.7.3)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.7.3...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.0 (2020-06-17)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.0)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.2...HEAD)
- [cyberark/conjur-api-dotnet v2.0.0 (2020-06-10)](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.0.0)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.6.0...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v2.2.1...HEAD)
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
- [cyberark/conjur-puppet v2.0.3 (2020-05-10)](https://github.com/cyberark/conjur-puppet/releases/tag/v2.0.3)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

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

### [cyberark/conjur v1.7.0](https://github.com/cyberark/conjur/releases/tag/v1.7.0) (2020-05-29)

#### Added
- The Kubernetes authentication /inject-client-cert endpoint now generates
an authentication audit event with the k8s-inject-client-cert operation
([cyberark/conjur#1538](https://github.com/cyberark/conjur/issues/1538)).
- Adds a CertMissingCNEntry error to improve visibility of Kubernetes authenticator failures ([cyberark/conjur#1278](cyberark/conjur/issues/1278)).
- Logs the authenticator used when the authentication-container-name annotation is missing ([conjurinc/dap-support#69](https://github.com/conjurinc/dap-support/issues/69)) - [PR](https://github.com/cyberark/conjur/pull/1526).

#### Changed
- Updated the title of status page to Conjur Status from Conjur ([conjurinc/dap-support](https://github.com/conjurinc/dap-support/issues/75)) - [PR](https://github.com/cyberark/conjur/pull/1499).
- Policy load API endpoints now default to the application/x-yaml content-type if no content type is provided in the request ([conjurinc/dap-support#74](https://github.com/conjurinc/dap-support/issues/74)) - [PR](https://github.com/cyberark/conjur/pull/1505).
- ActiveSupport uses SHA1 instead of MD5 ([cyberark/conjur#1418](https://github.com/cyberark/conjur/issues/1418)).
- Authentication audit events now use separate operations for authenticate,
login, and validate-status workflows
([cyberark/conjur#1054](https://github.com/cyberark/conjur/issues/1054)).
- Authentication workflow checks origin before credentials to insure a request can authenticate before authenticating ([cyberark/conjur#1568](https://github.com/cyberark/conjur/issues/1568)).

#### Fixed
- The k8s authenticator correctly authenticates an app using the host ID to specify
the k8s resource constraints and an annotation to specify the authenticator
container name using the "authn-k8s" prefix ([cyberark/conjur#1535](https://github.com/cyberark/conjur/issues/1535), [conjurinc/dap-support#79](https://github.com/conjurinc/dap-support/issues/79)) - [PR](https://github.com/cyberark/conjur/pull/1499).
- Fixed exception in conjurctl when loading policy ([conjurinc/dap-support#80](https://github.com/conjurinc/dap-support/issues/80)) - [PR](https://github.com/cyberark/conjur/pull/1510).

#### Removed
- Images are no longer published to Quay.io.

### [cyberark/conjur v1.7.1](https://github.com/cyberark/conjur/releases/tag/v1.7.1) (2020-06-03)

#### Added
- Print version on server startup ([cyberark/conjur#1531](https://github.com/cyberark/conjur/issues/1531))

#### Fixed
- rake policy:load fails when loading policy ([cyberark/conjur#1581](https://github.com/cyberark/conjur/issues/1581))

### [cyberark/conjur v1.7.2](https://github.com/cyberark/conjur/releases/tag/v1.7.2) (2020-06-08)

#### Fixed
- The Conjur version is now printed on server startup, after running conjurctl server
([cyberark/conjur#1590](https://github.com/cyberark/conjur/pull/1590))
- Raise proper error of an authn request with a non-existing user to the authn
authenticator ([cyberark/conjur#1591](https://github.com/cyberark/conjur/pull/1591))

### [cyberark/conjur v1.7.3](https://github.com/cyberark/conjur/releases/tag/v1.7.3) (2020-06-11)

#### Fixed
- Host Factory Host creation no longer makes unecessary database queries, causing
performance issues with large numbers of created hosts
([cyberark/conjur#1605](https://github.com/cyberark/conjur/issues/1605))

### [cyberark/conjur-oss-helm-chart v2.0.0](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.0) (2020-06-17)

#### Added
- Adds password authentication for the backend Postgres database connection.
- Adds TLS support between the Conjur pod and the Postgres pod.
- Adds default auto-generation of the Postgres connection password and
TLS certificate.
- Conjur TLS CA signing certificate and signed certificate for Conjur
- Postgres database TLS certificate and key
- Postgres database TLS certificate and key
- Adds mechanism for user to set their own TLS CA and signed certificates
for Conjur.

#### Changed
- Pins default Conjur version to current stable release 1.5.
- Sets default pullPolicy for Nginx and Postgres to Always.

#### Fixed
- Fixes an issue with the use of persistent volume store so that the
Postgres database contents are preserved across pod resets
and helm upgrades.

### [cyberark/conjur-api-dotnet v2.0.0](https://github.com/cyberark/conjur-api-dotnet/releases/tag/v2.0.0) (2020-06-10)

#### Added
- Conjur V5 API support ([cyberark/conjur-api-dotnet#43](https://github.com/cyberark/conjur-api-dotnet/issues/43))
- Ability to control "limit" and "offset" for ListUsers() and ListVariables()

#### Removed
- Conjur V4 API support (see [v4 branch](https://github.com/cyberark/conjur-api-dotnet/tree/v4)
for v4 API support)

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

### [cyberark/conjur-puppet v2.0.3](https://github.com/cyberark/conjur-puppet/releases/tag/v2.0.3) (2020-05-10)

#### Changed
- We now encode the variable id before retrieving it from Conjur v5.
Spaces are encoded into "%20" and slashes into "%2F"
([cyberark/conjur-puppet#72](https://github.com/cyberark/conjur-puppet/issues/72))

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
