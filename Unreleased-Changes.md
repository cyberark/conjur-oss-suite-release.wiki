# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2023-04-21

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.19.3 (2023-04-17)](https://github.com/cyberark/conjur/releases/tag/v1.19.3)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.3.0...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.6 (2023-03-09)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.6)

### Conjur SDK

- [cyberark/conjur-cli-go v8.0.5 (2023-03-24)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.5)
- [cyberark/conjur-cli-go v8.0.6 (2023-04-17)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.6)
- [cyberark/conjur-cli-go v8.0.7 (2023-04-18)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.7)
- [cyberark/conjur-cli-go v8.0.8 (2023-04-19)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.8)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.11.0...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.4.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.7...HEAD)
- [cyberark/conjur-service-broker v1.2.9 (2023-04-10)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.9)
- [cyberark/conjur-authn-k8s-client v0.25.0 (2023-03-17)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.25.0)
- [cyberark/secrets-provider-for-k8s v1.4.6 (2023-01-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.6)
- [cyberark/secrets-provider-for-k8s v1.5.0 (2023-04-12)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.5.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.5.0...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.5...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.16 (2022-12-27)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.16)
- [cyberark/secretless-broker v1.7.17 (2023-04-17)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.17)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.5...HEAD)
- [cyberark/summon-conjur v0.7.0 (2023-03-10)](https://github.com/cyberark/summon-conjur/releases/tag/v0.7.0)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.19.3](https://github.com/cyberark/conjur/releases/tag/v1.19.3) (2023-04-17)

#### Added
- Conjur now logs when it detects that the Conjur configuration file
(conjur.yml) or directory permissions prevent the Conjur server from
successfully reading it. Conjur also now logs at the DEBUG level when it
detects that either the directory or file do not exist.
[cyberark/conjur#2715](https://github.com/cyberark/conjur/pull/2715)
- Account admin roles now have a corresponding resource. This ensures that
access controls work as expected for this role to access itself.
[cyberark/conjur#2757](https://github.com/cyberark/conjur/pull/2757)

#### Changed
- Removes support for disabling the CONJUR_FEATURE_PKCE_SUPPORT_ENABLED flag.
[cyberark/conjur#2713](https://github.com/cyberark/conjur/pull/2713)
- Routes on the /roles/ API endpoints now correctly verify the existing of
a Role and return 404 when it doesn't exist or the caller has insufficient
privilege.
[cyberark/conjur#2755](https://github.com/cyberark/conjur/pull/2755)

#### Fixed
- Fixed a thread-safety bug in secret retrieval when multiple threads attempt
to decrypt a secret value with Slosilo/OpenSSL.
[cyberark/slosilo#31](https://github.com/cyberark/slosilo/pull/31)
[cyberark/conjur#2718](https://github.com/cyberark/conjur/pull/2718)
- Incomplete HTTP proxy support in the Kubernetes Authenticator is fixed. This
allows for an HTTP proxy between Conjur and the Kubernetes API.
[cyberark/conjur#2766](https://github.com/cyberark/conjur/pull/2766)

#### Security
- Updated github-pages version in docs/Gemfile to allow upgrading activesupport
to v7.0.4.2 to resolve CVE-2022-22796
[cyberark/conjur#2729](https://github.com/cyberark/conjur/pull/2729)
- Upgraded rack to v2.2.6.3 to resolve CVE-2023-27530
[cyberark/conjur#2739](https://github.com/cyberark/conjur/pull/2739)
- Upgraded rack to v2.2.6.4 to resolve CVE-2023-27539
[cyberark/conjur#2750](https://github.com/cyberark/conjur/pull/2750)
- Updated nokogiri to 1.14.3 for CVE-2023-29469 and CVE-2023-28484 and rails to
6.1.7.3 for CVE-2023-28120 in Gemfile.lock, nokogiri to 1.1.4.3 for CVE-2023-29469
and commonmarker to 0.23.9 for CVE-2023-24824 and CVE-2023-26485 in docs/Gemfile.lock
(all Medium severity issues flagged by Dependabot)
[cyberark/conjur#2776](https://github.com/cyberark/conjur/pull/2776)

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

### [cyberark/conjur-cli-go v8.0.8](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.8) (2023-04-19)

#### Fixed
- Fixed piping input to conjur init confirmation prompts
[cyberark/conjur-cli-go#127](https://github.com/cyberark/conjur-cli-go/pull/127)
- Made command help text more consistent
[cyberark/conjur-cli-go#123](https://github.com/cyberark/conjur-cli-go/pull/123)

### [cyberark/conjur-service-broker v1.2.9](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.9) (2023-04-10)

#### Security
- Update rack in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 2.2.6.4 to address CVE-2023-27539,
and activesupport in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 6.1.7.3 for CVE-2023-28120 (not vulnerable)
[cyberark/conjur-service-broker#323](https://github.com/cyberark/conjur-service-broker/pull/323)
- Update rack in Gemfile.lock and tests/integration/test-app/Gemfile.lock to 2.2.6.3
for CVE-2023-27630 (not vulnerable)
[cyberark/conjur-service-broker#320](https://github.com/cyberark/conjur-service-broker/pull/320)

### [cyberark/conjur-authn-k8s-client v0.25.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.25.0) (2023-03-17)

#### Changed
- Upgrade ruby from 2.4 to 3.1 in bin/test-workflow/test_app_summon/Dockerfile
[cyberark/conjur-authn-k8s-client#508](https://github.com/cyberark/conjur-authn-k8s-client/pull/508)
- Upgrade base image in Dockerfiles to 1.19 and necessary dependencies
[cyberark/conjur-authn-k8s-client#502](https://github.com/cyberark/conjur-authn-k8s-client/pull/502)
- Add a wait for the master before provisioning the follower in the CI tests.
[cyberark/conjur-authn-k8s-client#499](https://github.com/cyberark/conjur-authn-k8s-client/pull/499)
- The version from the automated release should be used in the start up logs
[cyberark/conjur-authn-k8s-client#503](https://github.com/cyberark/conjur-authn-k8s-client/pull/503)
- Update the docs for service account secret
[cyberark/conjur-authn-k8s-client#509](https://github.com/cyberark/conjur-authn-k8s-client/pull/509)

#### Removed
- Removed support for Conjur v4 and the CONJUR_VERSION env variable
[cyberark/conjur-authn-k8s-client#505](https://github.com/cyberark/conjur-authn-k8s-client/pull/505)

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

### [cyberark/secretless-broker v1.7.17](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.17) (2023-04-17)

#### Changed
- Updated Go version to 1.19
[cyberark/secretless-broker#1491](https://github.com/cyberark/secretless-broker/pull/1491)

#### Security
- Updated github.com/aws/aws-sdk-go to v1.44.0 to remove security issues
[cyberark/secretless-broker#1490](https://github.com/cyberark/secretless-broker/pull/1490)
- Updated golang.org/x/net to v0.7.0 to remove CVE-2022-41723
[cyberark/secretless-broker#1488](https://github.com/cyberark/secretless-broker/pull/1488)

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
