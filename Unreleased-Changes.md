# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-08-17

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.12.0 (2021-06-25)](https://github.com/cyberark/conjur/releases/tag/v1.12.0)
- [cyberark/conjur v1.13.0 (2021-07-29)](https://github.com/cyberark/conjur/releases/tag/v1.13.0)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.13.0...HEAD)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.1.1...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli v6.2.4 (2021-07-01)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.4)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.7.1...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v7.0.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.5...HEAD)

### Platform Integrations

- [cyberark/conjur-service-broker v1.2.0 (2021-06-09)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.0)
- [cyberark/conjur-service-broker v1.2.1 (2021-08-02)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.1)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.21.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.1.4 (2021-06-30)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.4)
- [cyberark/secrets-provider-for-k8s v1.1.5 (2021-08-13)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.5)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.0 (2021-08-12)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.0)

### Secretless Broker

- [cyberark/secretless-broker v1.7.4 (2021-06-30)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.4)
- [cyberark/secretless-broker v1.7.5 (2021-08-04)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.5)

### Summon

- [cyberark/summon v0.9.0 (2021-07-19)](https://github.com/cyberark/summon/releases/tag/v0.9.0)
- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.0...HEAD)
- [cyberark/summon-conjur v0.5.5 (2021-06-01)](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.5)
- [cyberark/summon-conjur v0.6.0 (2021-08-11)](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.0)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.12.0](https://github.com/cyberark/conjur/releases/tag/v1.12.0) (2021-06-25)

#### Added
- The JWT Authenticator (authn-jwt) supports authenticating third-party vendors that utilize JWT.
See [design](https://github.com/cyberark/conjur/blob/master/design/authenticators/authn_jwt/authn_jwt_solution_design.md)
- Set MAX_REQUESTS_PER_CONNECTION to infinity and introduced an
environment variable to allow users to set their own value,
see PR for further information:
[cyberark/conjur#2282](https://github.com/cyberark/conjur/issues/2282)

#### Changed
- Parsing a Conjur config with invalid YAML content now outputs a more user
friendly error message without a stack trace.
[cyberark/conjur#2256](https://github.com/cyberark/conjur/issues/2256)
- Set the Puma process explicitly to reliably restart the correct process
when the Conjur configuration is reloaded.
[cyberark/conjur#2291](https://github.com/cyberark/conjur/pull/2291)

#### Security
- Upgrade bindata to 2.4.10 to resolve Unspecified Issue reported by JFrog Xray
[cyberark/conjur#2257](https://github.com/cyberark/conjur/issues/2257)

### [cyberark/conjur v1.13.0](https://github.com/cyberark/conjur/releases/tag/v1.13.0) (2021-07-29)

#### Added
- Added enforced claims support to JWT generic vendor configuration. [ONYX-10520](https://ca-il-jira.il.cyber-ark.com:8443/browse/ONYX-10520)
- Added claims mapping support to JWT generic vendor configuration. [ONYX-10850](https://ca-il-jira.il.cyber-ark.com:8443/browse/ONYX-10850)
- Added audience check to JWT generic vendor configuration. [ONYX-10512](https://ca-il-jira.il.cyber-ark.com:8443/browse/ONYX-10512)

#### Security
- Bump cyberark/ubi-ruby-fips from 1.0.3 to 1.0.4 to address CVE-2021-33910.
[cyberark/conjur#2333](https://github.com/cyberark/conjur/issues/2333)
- Upgraded addressable in ./Gemfile.lock and ./docs/Gemfile.lock to 2.8.0 to resolve
GHSA-jxhc-q857-3j6g [cyberark/conjur#2311](https://github.com/cyberark/conjur/pull/2311)
- Previously, OIDC authentication requests that included a user ID in the URL
path would return a Conjur access token without requiring a valid OIDC token
in the request. OIDC authentication requests that attempt to include a user ID
in the URL path now return a 404 Not Found response.
[Security Bulletin](https://github.com/cyberark/conjur/security/advisories/GHSA-6xj8-59gr-4jp3)

### [cyberark/conjur-cli v6.2.4](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.4) (2021-07-01)

#### Changed
- Upgraded conjur-api dependency to 5.3.5.
[cyberark/conjur-cli#310](https://github.com/cyberark/conjur-cli/issues/310)

### [cyberark/conjur-service-broker v1.2.0](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.0) (2021-06-09)

#### Added
- Service Broker API spec 2.15 and above provide organization_name and space_name.
If these are available, they are added as annotations on the organization and space policies
that are created in Conjur. Note that this requires Conjur Open Source v1.3.7+ and Conjur
Enterprise (formerly Dynamic Access Provider) v11.3.0+; prior to these versions, Conjur
did not support adding annotations to policy resources.
[cyberark/conjur-service-broker#238](https://github.com/cyberark/conjur-service-broker/issues/238)

#### Security
- Updated addressable to 2.8.0 to resolve GHSA-jxhc-q857-3j6g
[cyberark/conjur-service-broker#251](https://github.com/cyberark/conjur-service-broker/pull/251)
- Updated puma to 5.3.1 to resolve GHSA-q28m-8xjw-8vr5
[cyberark/conjur-service-broker#246](https://github.com/cyberark/conjur-service-broker/issues/246)
- Updated nokogiri to 1.11.5 to resolve GHSA-7rrm-v45f-jp64
[cyberark/conjur-service-broker#246](https://github.com/cyberark/conjur-service-broker/issues/246)
- Updated rails packages (activesupport, railties, actionview) to 5.2.4.6 to resolve CVE-2021-22885
[cyberark/conjur-service-broker#241](https://github.com/cyberark/conjur-service-broker/issues/241)

### [cyberark/conjur-service-broker v1.2.1](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.1) (2021-08-02)

#### Fixed
- The service broker's ./manifest.yml now explicitly specifies a pinned version of the Ruby Buildpack,
[ruby-buildpack.git#v1.8.37](https://github.com/cloudfoundry/ruby-buildpack/releases/tag/v1.8.37),
to ensure the pinned Ruby version in the Gemfile is available when the the service broker is deployed
onto TAS foundation.
[cyberark/conjur-service-broker#254](https://github.com/cyberark/conjur-service-broker/issues/254)

### [cyberark/secrets-provider-for-k8s v1.1.4](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.4) (2021-06-30)

#### Changed
- Update RH base image to ubi8/ubi instead of rhel7/rhel.
[PR cyberark/secrets-provider-for-k8s#328](https://github.com/cyberark/secrets-provider-for-k8s/pull/328)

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

### [cyberark/terraform-provider-conjur v0.6.0](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.0) (2021-08-12)

#### Added
- Build for Apple M1 silicon.
[cyberark/terraform-provider-conjur#84](https://github.com/cyberark/terraform-provider-conjur/issues/84)

### [cyberark/secretless-broker v1.7.4](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.4) (2021-06-30)

#### Changed
- Update RH base image to ubi8/ubi instead of rhel7/rhel.
[PR cyberark/secretless-broker#1411](https://github.com/cyberark/secretless-broker/pull/1411)

### [cyberark/secretless-broker v1.7.5](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.5) (2021-08-04)

#### Security
- Updated addressable to 2.8.0 in docs/Gemfile.lock to resolve GHSA-jxhc-q857-3j6g
[cyberark/secretless-broker#1418](https://github.com/cyberark/secretless-broker/pull/1418)
- Updated github.com/gogo/protobuf to 1.3.2 to resolve CVE-2021-3121
[cyberark/secretless-broker#1418](https://github.com/cyberark/secretless-broker/pull/1418)

### [cyberark/summon v0.9.0](https://github.com/cyberark/summon/releases/tag/v0.9.0) (2021-07-19)

#### Added
- Build for Apple M1 silicon.
[cyberark/summon#216](https://github.com/cyberark/summon/issues/216)

#### Fixed
- Default provider path can be overridden via the SUMMON_PROVIDER_PATH environment variable,
resolving an issue where providers cannot be found when installed via homebrew in a non-default location.
[cyberark/summon#213](https://github.com/cyberark/summon/issues/213)

### [cyberark/summon-conjur v0.5.5](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.5) (2021-06-01)

#### Security
- Update golang.org/x/crypto to address CVE-2020-29652.
[PR cyberark/summon-conjur#84](https://github.com/cyberark/summon-conjur/pull/84)

### [cyberark/summon-conjur v0.6.0](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.0) (2021-08-11)

#### Added
- Build for Apple M1 silicon.
[cyberark/summon-conjur#88](https://github.com/cyberark/summon-conjur/issues/88)
