# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2020-12-03

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.0 (2020-11-06)](https://github.com/cyberark/conjur/releases/tag/v1.11.0)
- [cyberark/conjur v1.11.1 (2020-11-19)](https://github.com/cyberark/conjur/releases/tag/v1.11.1)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.1...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.2 (2020-12-02)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.2)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.2...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go v0.6.1 (2020-12-02)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.6.1)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 v0.1.1 (2020-11-05)](https://github.com/cyberark/conjur-api-python3/releases/tag/v0.1.1)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/conjur-authn-k8s-client v0.19.0 (2020-10-08)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.0)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.1.1 (2020-11-24)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.1)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.1...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.1...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.1 (2020-10-20)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.1)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.1...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.3...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.0](https://github.com/cyberark/conjur/releases/tag/v1.11.0) (2020-11-06)

#### Added
- GCP authenticator (authn-gcp) supports authenticating from Google Cloud Function (GCF)
using a GCE instance identity token. See [design](design/authenticators/authn_gcp/authn_gcp_solution_design.md)
for details. [cyberark/conjur#1804](https://github.com/cyberark/conjur/issues/1804)

#### Changed
- Conjur now raises an ExecCommandError error instead of a CertInstallationError
error in case it failed to install the client certificate during authn-k8s.
[cyberark/conjur#1860](https://github.com/cyberark/conjur/issues/1860)

#### Fixed
- Conjur now raises an Unauthorized error when a user attempts to rotate the API key of a
nonexistent role. Previously, the operation would result in a successful rotation of the
existing user's API key, with no indication that the target of the operation had changed.
[cybeark/conjur#1914](https://github.com/cyberark/conjur/issues/1914)

#### Security
- Bumped Ruby version from 2.5.1 to 2.5.8 to address
[CVE-2020-10663](https://nvd.nist.gov/vuln/detail/CVE-2020-10663).
[cyberark/conjur#1906](https://github.com/cyberark/conjur/pull/1906)

### [cyberark/conjur v1.11.1](https://github.com/cyberark/conjur/releases/tag/v1.11.1) (2020-11-19)

#### Added
- UBI-based Conjur image to support Conjur server running on OpenShift. Image
will be published to RedHat Container Registry.
[cyberark/conjur#1883](https://github.com/cyberark/conjur/issues/1883)

### [cyberark/conjur-oss-helm-chart v2.0.2](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.2) (2020-12-02)

#### Changed
- Default Conjur version is upgraded from 1.5 to 1.11. Default Postgres
version is upgraded from 10.12 to 10.14.
[cyberark/conjur-oss-helm-chart#112](https://github.com/cyberark/conjur-oss-helm-chart/issues/112),
[cyberark/conjur-oss-helm-chart#108](https://github.com/cyberark/conjur-oss-helm-chart/issues/108)
- Image tag values must now include surrouding quotes when they are
set in a values.yaml file. Arbitrary tag strings are allowed now
(e.g. "latest" is allowable).
[cyberark/conjur-oss-helm-chart#106](https://github.com/cyberark/conjur-oss-helm-chart/issues/106)

### [cyberark/conjur-api-go v0.6.1](https://github.com/cyberark/conjur-api-go/releases/tag/v0.6.1) (2020-12-02)

#### Changed
- Errors from YAML parsing are now breaking and visible in logs.
[cyberark/conjur-api-go#74](https://github.com/cyberark/conjur-api-go/issues/74)

### [cyberark/conjur-api-python3 v0.1.1](https://github.com/cyberark/conjur-api-python3/releases/tag/v0.1.1) (2020-11-05)

#### Added
- Method whoami is now available in both CLI and API (requires Conjur v1.9+).
[cyberark/conjur-api-python3#68](https://github.com/cyberark/conjur-api-python3/pull/68)

#### Changed
- Removed references to enum.auto to support Python3.5
[cyberark/conjur-api-python3#43](https://github.com/cyberark/conjur-api-python3/issues/43).

### [cyberark/conjur-authn-k8s-client v0.19.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.0) (2020-10-08)

#### Added
- Users can set the DEBUG environment variable to run the client in debug mode and view more log messages.
[cyberark/conjur-authn-k8s-client#134](https://github.com/cyberark/conjur-authn-k8s-client/issues/134)
- Errors in the certificate injection process on login are now printed to the client logs.
[cyberark/conjur-authn-k8s-client#/170](https://github.com/cyberark/conjur-authn-k8s-client/issues/170)

#### Changed
- Detailed logs moved from Info to Debug log level to decrease verbosity of log messages.
[cyberark/conjur-authn-k8s-client#134](https://github.com/cyberark/conjur-authn-k8s-client/issues/134)
- Log level suffix was removed from log identifiers (e.g. CAKC001**E** -> CAKC001). To
avoid conflicts, some log identifiers had to be changed. See [log_messages.go](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/pkg/log/log_messages.go)
for updated log identifiers.
[cyberark/conjur-authn-k8s-client#134](https://github.com/cyberark/conjur-authn-k8s-client/issues/134)
- Log messages now show microseconds, for clarity and easier troubleshooting.
[cyberark/conjur-authn-k8s-client#164](https://github.com/cyberark/conjur-authn-k8s-client/issues/164)

### [cyberark/secrets-provider-for-k8s v1.1.1](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.1) (2020-11-24)

#### Added
- An edge tag is published for every successful master build.
[cyberark/secrets-provider-for-k8s#234](https://github.com/cyberark/secrets-provider-for-k8s/pull/234)

#### Changed
- Uses logger from k8s authenticator client; its timestamp format contains milliseconds precision.
[cyberark/secrets-provider-for-k8s#221](https://github.com/cyberark/secrets-provider-for-k8s/issues/221)
- Update k8s authenticator client version to
[0.19.0](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0190---2020-10-08),
which adds some fixes around cert injection failure (see also changes in
[0.18.1](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0181---2020-09-13)).
[cyberark/secrets-provider-for-k8s#247](https://github.com/cyberark/secrets-provider-for-k8s/pull/247)

#### Fixed
- The version that is printed at the product's startup now includes the git commit
hash instead of a hard-coded 'dev' string.
[cyberark/secrets-provider-for-k8s#256](https://github.com/cyberark/secrets-provider-for-k8s/issues/256)

### [cyberark/secretless-broker v1.7.1](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.1) (2020-10-20)

#### Added
- The vault provider now supports loading secrets from the KV Version 2 secret
engine. Reference a secret in Vault using the right path and a field
navigation in the Secretless configuration.
[cyberark/secretless-broker#1331](https://github.com/cyberark/secretless-broker/issues/1331)

#### Changed
- Update k8s authenticator client version to
[0.19.0](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0190---2020-10-08),
which adds some fixes around cert injection failure (see also changes in
[0.18.1](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/CHANGELOG.md#0181---2020-09-13)).
[cyberark/secretless-broker#1352](https://github.com/cyberark/secretless-broker/pull/1352)
