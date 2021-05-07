# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-05-07

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.6 (2021-04-28)](https://github.com/cyberark/conjur/releases/tag/v1.11.6)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.6...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.3...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.7.1...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v7.0.1...HEAD)
- [cyberark/conjur-api-ruby v5.3.5 (2021-05-04)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.5)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.5...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.0...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.1.5...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.1...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.3...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.5.0 (2021-05-06)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.5.0)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.5.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.3...HEAD)

### Summon

- [cyberark/summon v0.8.4 (2021-05-04)](https://github.com/cyberark/summon/releases/tag/v0.8.4)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.4...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.6](https://github.com/cyberark/conjur/releases/tag/v1.11.6) (2021-04-28)

#### Added
- File API_VERSION containing the current Conjur API Version, which corresponds to a
release of the [Conjur OpenAPI Spec](https://github.com/cyberark/conjur-openapi-spec).
[cyberark/conjur#2086](https://github.com/cyberark/conjur/pull/2086)
- Status page details section now displays the Conjur API version.
[cyberark/conjur#2130](https://github.com/cyberark/conjur/issues/2130)

#### Changed
- The batch secret retrieval endpoint now returns a 406 Not Acceptable instead
of a 500 error when a secret with incompatible encoding is requested.
[cyberark/conjur#2124](https://github.com/cyberark/conjur/pull/2124)

#### Fixed
- Fix bug where running conjurctl server or conjurctl account create with
non-alpha-numeric passwords sent via stdin raised an error.
[cyberark/conjur#2083](https://github.com/cyberark/conjur/issues/2083)

#### Security
- Upgrade github-pages in docs/Gemfile to resolve CVE-2021-28834 in kramdown dependency [cyberark/conjur#2099](https://github.com/cyberark/conjur/issues/2099)
- Bump cyberark/ubi-ruby-fips from 1.0.1 to 1.0.2 to address CVE-2021-20305.
[cyberark/conjur#2120](https://github.com/cyberark/conjur/issues/2120)

### [cyberark/conjur-api-ruby v5.3.5](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.5) (2021-05-04)

#### Added
- Add rest_client_options option to Conjur.configuration. This allows users to
configure the RestClient instance used by Conjur API to communicate with the Conjur
server.
[cyberark/conjur-api-ruby#188](https://github.com/cyberark/conjur-api-ruby/issues/188)

#### Changed
- Replace monkey patching RestClient::Request with defaults on Conjur.configuration.rest_client_options
in order to limit the scope of the default :ssl_cert_store option only to inside
Conjur API.
[cyberark/conjur-api-ruby#188](https://github.com/cyberark/conjur-api-ruby/issues/188)

### [cyberark/terraform-provider-conjur v0.5.0](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.5.0) (2021-05-06)

#### Added
- Validated support with Terraform v0.15. Please note that in v0.15, behavior
around [sensitive output values](https://www.terraform.io/upgrade-guides/0-15.html#sensitive-output-values)
changed; with Terraform v0.15, you must mark output values with
"sensitive: true" if its definition includes any Conjur-provided secret values.
[cyberark/terraform-provider-conjur#76](https://github.com/cyberark/terraform-provider-conjur/issues/76)

#### Changed
- Plugin now uses the [Terraform Plugin SDK](https://github.com/hashicorp/terraform-plugin-sdk)
instead of Terraform core as its plugin library. With this change, the Go
version was also incremented to 1.15.
[cyberark/terraform-provider-conjur#76](https://github.com/cyberark/terraform-provider-conjur/issues/76)

### [cyberark/summon v0.8.4](https://github.com/cyberark/summon/releases/tag/v0.8.4) (2021-05-04)

#### Added
- Adds apk package to the release artefacts.
[cyberark/summon#209](https://github.com/cyberark/summon/issues/209)
