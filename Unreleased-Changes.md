# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-08-24

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.17.7 (2022-06-29)](https://github.com/cyberark/conjur/releases/tag/v1.17.7)
- [cyberark/conjur v1.18.0 (2022-08-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.0)
- [cyberark/conjur v1.18.1 (2022-08-01)](https://github.com/cyberark/conjur/releases/tag/v1.18.1)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.18.1...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.5 (2022-08-17)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.5)

### Conjur SDK

- [cyberark/conjur-cli v6.2.6 (2022-01-31)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.6)
- [cyberark/conjur-cli v6.2.7 (2022-05-09)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.7)
- [cyberark/conjur-cli v6.2.8 (2022-08-16)](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.8)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/cyberark-conjur-cli/compare/v7.1.0...HEAD)
- [cyberark/conjur-api-ruby v5.4.0 (2022-08-16)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.4.0)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.4...HEAD)
- [cyberark/conjur-service-broker v1.2.6 (2022-08-16)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.6)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.6...HEAD)
- [cyberark/conjur-authn-k8s-client v0.23.7 (2022-07-12)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.7)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.23.7...HEAD)
- [cyberark/secrets-provider-for-k8s v1.4.4 (2022-07-12)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.4)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.3 (2022-08-17)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.3)

### Secretless Broker

- [cyberark/secretless-broker v1.7.14 (2022-08-17)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.14)

### Summon

- [cyberark/summon v0.9.4 (2022-08-18)](https://github.com/cyberark/summon/releases/tag/v0.9.4)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.17.7](https://github.com/cyberark/conjur/releases/tag/v1.17.7) (2022-06-29)

#### Changed
- Made simplecov a dev/test dependency
[cyberark/conjur#2564](https://github.com/cyberark/conjur/pull/2564)
- Added configuration for token TTL
[cyberark/conjur#2510](https://github.com/cyberark/conjur/pull/2510)
- Added configuration for default value for maximum number of results return to /resources request
[cyberark/conjur#2510](https://github.com/cyberark/conjur/pull/2510)

#### Fixed
- Previously, the temporary schemas used to modify Conjur policy
caused the Postgres database catalog cache to leak memory over time,
leading to an eventual crash. Now, we recycle the database
connection after modifying policy to free this cache and prevent
the memory leak from occurring.
[cyberark/conjur#2584](https://github.com/cyberark/conjur/pull/2584)

#### Security
- Update rack to 2.2.3.1 to resolve CVE-2022-3023
[cyberark/conjur#2564](https://github.com/cyberark/conjur/pull/2564)
- Update nokogiri to 1.13.6 to resolve un-numbered libxml CVEs (both in main
Gemfile.lock and in docs/Gemfile.lock)
[cyberark/conjur#2558](https://github.com/cyberark/conjur/pull/2558)

### [cyberark/conjur v1.18.0](https://github.com/cyberark/conjur/releases/tag/v1.18.0) (2022-08-01)

#### Added
- Adds support for namespace label based identity scope for the Kubernetes Authenticator
[cyberark/conjur#2613](https://github.com/cyberark/conjur/pull/2613)

#### Changed
- Adds support for authentication using OIDC's code authorization flow
[cyberark/conjur#2595](https://github.com/cyberark/conjur/pull/2595)

#### Security
- Updated tzinfo to 1.2.10 to address CVE-2022-31163
[cyberark/conjur#2610](https://github.com/cyberark/conjur/pull/2610)

### [cyberark/conjur v1.18.1](https://github.com/cyberark/conjur/releases/tag/v1.18.1) (2022-08-01)

#### Changed
- Migrates OIDC Provider list to be accessable via an unauthentated
endpoint. This is not a concern as logins using this endpoint already
display the redirect endpoint on the login page.
[cyberark/conjur#2625](https://github.com/cyberark/conjur/pull/2625)

### [cyberark/conjur-oss-helm-chart v2.0.5](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.5) (2022-08-17)

#### Added
- Support for authn-jwt flow. [cyberark/conjur-oss-helm-chart#169](https://github.com/cyberark/conjur-oss-helm-chart/pull/169)

### [cyberark/conjur-cli v6.2.6](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.6) (2022-01-31)

#### Changed
- Allow activesupport >=6 as a dependency for ruby-3.0.2.
[cyberark/conjur-cli#339](https://github.com/cyberark/conjur-cli/pull/339)
- Add Ruby 3 tests in CI.
- Set Ruby 3 as default.
[cyberark/conjur-cli#344](https://github.com/cyberark/conjur-cli/pull/344)
- Bump conjur-api-ruby gem.
- Bump rake gem.

### [cyberark/conjur-cli v6.2.7](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.7) (2022-05-09)

#### Changed
- Remove support for Ruby versions 2.5 and 2.6 [cyberark/cyberark-conjur-cli-docker-based#351](https://github.com/cyberark/cyberark-conjur-cli-docker-based/pull/351)

### [cyberark/conjur-cli v6.2.8](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.8) (2022-08-16)

#### Fixed
- Fixed rubygems delivery [cyberark/cyberark-conjur-cli-docker-based#354](https://github.com/cyberark/cyberark-conjur-cli-docker-based/pull/354)

### [cyberark/conjur-api-ruby v5.4.0](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.4.0) (2022-08-16)

#### Added
- Added support for OIDC V2 authentication endpoint.
[cyberark/cojnur-api-ruby#207](https://github.com/cyberark/conjur-api-ruby/pull/207)
- Added support for OIDC authenticator providers endpoint.
[cyberark/cojnur-api-ruby#207](https://github.com/cyberark/conjur-api-ruby/pull/207)

#### Changed
- Remove support for Ruby versions <2.7 which are [end of life](https://endoflife.date/ruby).
[cyberark/conjur-api-ruby#206](https://github.com/cyberark/conjur-api-ruby/pull/206)
- Adding operation call to fetch authentication providers
[cyberark/conjur-api-ruby#206](https://github.com/cyberark/conjur-api-ruby/pull/206)

### [cyberark/conjur-service-broker v1.2.6](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.6) (2022-08-16)

#### Security
- Updated tzinfo to 1.2.10 in Gemfile.lock and test/integration/test-app/Gemfile.lock to
resolve CVE-2022-31163
[cyberark/conjur-service-broker#289](https://github.com/cyberark/conjur-service-broker/pull/289)
- Updated rails-html-sanitizer to 1.4.3 to resolve CVE-2022-32209
[cyberark/conjur-service-broker#288](https://github.com/cyberark/conjur-service-broker/pull/288)

### [cyberark/conjur-authn-k8s-client v0.23.7](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.7) (2022-07-12)

#### Changed
- Updated dev/Dockerfile.debug and removed bin/test-workflow/test-app-summon/Dockerfile.builder
and bin/test-workflow/test-app-summon/Dockerfile.oc
[cyberark/conjur-authn-k8s-client#480](https://github.com/cyberark/conjur-authn-k8s-client/pull/480)

### [cyberark/secrets-provider-for-k8s v1.4.4](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.4) (2022-07-12)

#### Changed
- Updated multiple go dependencies
[cyberark/secrets-provider-for-k8s#477](https://github.com/cyberark/secrets-provider-for-k8s/pull/477)

#### Fixed
- Fixes the following error seen on boot up when the status volumemount is not added
"open /conjur/status/conjur-secrets-unchanged.sh: no such file or directory"
[cyberark/secrets-provider-for-k8s#479](https://github.com/cyberark/secrets-provider-for-k8s/pull/479)

#### Security
- Add replace statements to go.mod to prune vulnerable dependency versions from the dependency tree.
[cyberark/secrets-provider-for-k8s#478](https://github.com/cyberark/secrets-provider-for-k8s/pull/478)

### [cyberark/terraform-provider-conjur v0.6.3](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.3) (2022-08-17)

#### Changed
- Updated Terraform Plugin SDK to v2. This removes support for Terraform 0.11.
[cyberark/terraform-provider-conjur#106](https://github.com/cyberark/terraform-provider-conjur/pull/106)
- Updated direct dependencies (conjur-api-go -> 0.10.1 and github.com/hashicorp/terraform-plugin-sdk -> 1.17.2)
[cyberark/terraform-provider-conjur#102](https://github.com/cyberark/terraform-provider-conjur/pull/102)

#### Security
- Add replace statements to go.mod to remove 3rd party dependencies with known vulnerabilities from our
dependency tree. [cyberark/terraform-provider-conjur#103](https://github.com/cyberark/terraform-provider-conjur/pull/103)
[cyberark/terraform-provider-conjur#104](https://github.com/cyberark/terraform-provider-conjur/pull/104)
[cyberark/terraform-provider-conjur#105](https://github.com/cyberark/terraform-provider-conjur/pull/105)
[cyberark/terraform-provider-conjur#107](https://github.com/cyberark/terraform-provider-conjur/pull/107)

### [cyberark/secretless-broker v1.7.14](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.14) (2022-08-17)

#### Security
- Added replace & exclude statements to go.mod to remove dependency on
github.com/emicklei/go-restful v2.8.5 to resolve CVE-2022-1996
[cyberark/secretless-broker#1473](https://github.com/cyberark/secretless-broker/pull/1473)

### [cyberark/summon v0.9.4](https://github.com/cyberark/summon/releases/tag/v0.9.4) (2022-08-18)

#### Security
- Replaced gopkg.in/yaml.v2 v2.2.2 with v2.2.8 to address
SNYK-GOLANG-GOPKGINYAMLV2-1533594 and CVE-2019-11254
[cyberark/summon#236](https://github.com/cyberark/summon/pull/236)
