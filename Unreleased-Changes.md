# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2022-01-22

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.14.2 (2021-12-13)](https://github.com/cyberark/conjur/releases/tag/v1.14.2)
- [cyberark/conjur v1.15.0 (2021-12-21)](https://github.com/cyberark/conjur/releases/tag/v1.15.0)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.15.0...HEAD)
- [cyberark/conjur-openapi-spec v5.3.0 (2021-12-22)](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.3.0)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.5...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.1.0...HEAD)
- [cyberark/conjur-api-go v0.8.1 (2021-12-16)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.1)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.8.1...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 v7.1.0 (2021-12-22)](https://github.com/cyberark/conjur-api-python3/releases/tag/v7.1.0)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v7.1.0...HEAD)
- [cyberark/conjur-api-ruby v5.3.6 (2021-12-09)](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.6...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack v2.2.2 (2022-01-03)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.2)
- [cyberark/conjur-service-broker v1.2.2 (2021-11-03)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.2)
- [cyberark/conjur-service-broker v1.2.3 (2021-12-31)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.3)
- [cyberark/conjur-authn-k8s-client v0.23.0 (2022-01-14)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.0)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.23.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.2.0 (2021-11-30)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.2.0)
- [cyberark/secrets-provider-for-k8s v1.3.0 (2022-01-03)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.3.0)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.3.0...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.2...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.9 (2022-01-14)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.9)

### Summon

- [cyberark/summon v0.9.1 (2021-12-22)](https://github.com/cyberark/summon/releases/tag/v0.9.1)
- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.1...HEAD)
- [cyberark/summon-conjur v0.6.1 (2021-12-31)](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.1)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.14.2](https://github.com/cyberark/conjur/releases/tag/v1.14.2) (2021-12-13)

#### Changed
- Failed Login now writes the error code in the log
[#2424](https://github.com/cyberark/conjur/pull/2424)
- Bump cyberark base images from 1.0.5 to 1.0.6
[#2420](https://github.com/cyberark/conjur/pull/2420)
- Bump cyberark base images from 1.0.4 to 1.0.5
[#2418](https://github.com/cyberark/conjur/pull/2418)

#### Fixed
- Return 401 instead of 500 for invalid basic auth header.
[#1990](https://github.com/cyberark/conjur/issues/1990)
- Added check to stop hosts from setting passwords
[#1920](https://github/cyberark/conjur/issues/1920)

#### Security
- Bump gems related to openid_connect stack for improving the certificate
validation procedure during the OIDC keys discovery process
[cyberark/ONYX-13304](https://ca-il-jira.il.cyber-ark.com:8443/browse/ONYX-13304)

### [cyberark/conjur v1.15.0](https://github.com/cyberark/conjur/releases/tag/v1.15.0) (2021-12-21)

#### Added
- Added API endpoint to enable and disable GCP authenticator
[#2448](https://github.com/cyberark/conjur/pull/2448)

#### Fixed
- Check to stop hosts from setting passwords fixed for admin user
[#2440](https://github.com/cyberark/conjur/pull/2440)

### [cyberark/conjur-openapi-spec v5.3.0](https://github.com/cyberark/conjur-openapi-spec/releases/tag/v5.3.0) (2021-12-22)

#### Added
- Add new route for enabling authenticator with default service
[cyberark/conjur-openapi-spec#215](https://github.com/cyberark/conjur-openapi-spec/pull/215)

### [cyberark/conjur-api-go v0.8.1](https://github.com/cyberark/conjur-api-go/releases/tag/v0.8.1) (2021-12-16)

#### Changed
- Update Golang version to 1.17
[cyberark/conjur-api-go#121](https://github.com/cyberark/conjur-api-go/pull/121)
- Update Golang version to 1.16.
[cyberark/conjur-api-go#117](https://github.com/cyberark/conjur-api-go/pull/117)

### [cyberark/conjur-api-python3 v7.1.0](https://github.com/cyberark/conjur-api-python3/releases/tag/v7.1.0) (2021-12-22)

#### Added
- Init command is now strict to run in one of three modes described in SslVerificationMode enum
- For CLI Init flow, Additional certificate validation steps where added. for --self-signed and --ca-cert flows
- Support http domains if working in insecure mode
- The hostfactory method create token is now available in CLI and SDK to create a hostfactory token to manage hosts
and permissions in a dynamic way
[cyberark/conjur-api-python3#339](https://github.com/cyberark/conjur-api-python3/pull/339)
- Stop supporting Client initialization from disk.
- The list options --members-of, --permitted-roles, and --privilege are now available in the Conjur CLI

#### Fixed
- Fixed Load policy "hides" the error message

### [cyberark/conjur-api-ruby v5.3.6](https://github.com/cyberark/conjur-api-ruby/releases/tag/v5.3.6) (2021-12-09)

#### Changed
- Support ruby-3.0.2.
[cyberark/conjur-api-ruby#197](https://github.com/cyberark/conjur-api-ruby/pull/197)

### [cyberark/cloudfoundry-conjur-buildpack v2.2.2](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.2) (2022-01-03)

#### Changed
- Updated conjur-api-go to version 0.8.1
[cyberark/cloudfoundry-conjur-buildpack#131](https://github.com/cyberark/cloudfoundry-conjur-buildpack/pull/131)

### [cyberark/conjur-service-broker v1.2.2](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.2) (2021-11-03)

#### Security
- Updated Nokogiri to 1.12.5-x86_64-darwin to resolve
[CVE-2021-41098](https://github.com/advisories/GHSA-2rr5-8q37-2w7h)
[cyberark/conjur-service-broker#257](https://github.com/cyberark/conjur-service-broker/pull/257)

### [cyberark/conjur-service-broker v1.2.3](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.3) (2021-12-31)

#### Changed
- Updated to go 1.17 and conjur-api-go 0.8.1
[cyberark/conjur-service-broker#263](https://github.com/cyberark/conjur-service-broker/pull/263)

### [cyberark/conjur-authn-k8s-client v0.23.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.23.0) (2022-01-14)

#### Added
- Add support for tracing with OpenTelemetry. This adds a new function to the authenticator, AuthenticateWithContext. The existing funtion, Authenticate() is deprecated and will be removed in a future upddate. [cyberark/conjur-authn-k8s-client#423](https://github.com/cyberark/conjur-authn-k8s-client/pull/423)
- Add support for Authn-JWT flow. [cyberark/conjur-authn-k8s-client#426](https://github.com/cyberark/conjur-authn-k8s-client/pull/426)
- Add support for configuration via Pod Annotations. [[cyberark/conjur-authn-k8s-client#407](https://github.com/cyberark/conjur-authn-k8s-client/pull/407)

#### Changed
- The project Golang version is updated from the end-of-life v1.15 to version v1.17.
[cyberark/conjur-authn-k8s-client#416](https://github.com/cyberark/conjur-authn-k8s-client/pull/416)
[cyberark/conjur-authn-k8s-client#424](https://github.com/cyberark/conjur-authn-k8s-client/pull/424)
- Reduced default timeout for waitForFile from 1s to 50ms. [cyberark/conjur-authn-k8s-client#423](https://github.com/cyberark/conjur-authn-k8s-client/pull/423)
- Instead of getting K8s config object now you get Config Interface using NewConfigFromEnv() and ConfigFromEnv().
This is a breaking change for software that leverages the github.com/cyberark/conjur-authn-k8s-client/pkg/authenticator
Go package (e.g. Secretless and Secrets Provider for Kubernetes).
[cyberark/conjur-authn-k8s-client#425](https://github.com/cyberark/conjur-authn-k8s-client/pull/425)
- Instead of getting K8s authenticator object now you get Authenticator Interface using NewAuthenticator() and NewAuthenticatorWithAccessToken(). [cyberark/conjur-authn-k8s-client#425](https://github.com/cyberark/conjur-authn-k8s-client/pull/425)

#### Fixed
- Allows the Conjur certificate path in the conjur-config-cluster-prep Helm chart to be set to
any user specified directory. [cyberark/conjur-authn-k8s-client#434](https://github.com/cyberark/conjur-authn-k8s-client/pull/434)

### [cyberark/secrets-provider-for-k8s v1.2.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.2.0) (2021-11-30)

#### Added
- Adds validation for output filepaths and names in Push-to-File, requiring
valid Linux filenames that are unique across all secret groups.
[cyberark/secrets-provider-for-k8s#386](https://github.com/cyberark/secrets-provider-for-k8s/pull/386)
- Adds support for Push-to-File annotation conjur.org/conjur-secrets-policy-path.{secret-group}.
[cyberark/secrets-provider-for-k8s#392](https://github.com/cyberark/secrets-provider-for-k8s/pull/392)

#### Changed
- Push-to-File supports more intuitive output filepaths. Filepaths are
no longer required to contain the hard-coded mount path /conjur/secrets, and
can specify intermediate directories.
[cyberark/secrets-provider-for-k8s#381](https://github.com/cyberark/secrets-provider-for-k8s/pull/381)

### [cyberark/secrets-provider-for-k8s v1.3.0](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.3.0) (2022-01-03)

#### Added
- Push-to-File supports default filepaths for templates. [cyberark/secrets-provider-for-k8s#411](https://github.com/cyberark/secrets-provider-for-k8s/pull/411)
- Push-to-File supports custom file permissions for secret files. [cyberark/secrets-provider-for-k8s#408](https://github.com/cyberark/secrets-provider-for-k8s/pull/408)
- Adds support for tracing with OpenTelemetry. [cyberark/secrets-provider-for-k8s#398](https://github.com/cyberark/secrets-provider-for-k8s/pull/398)
- Adds support for Base64 encode/decode functions in custom templates. [cyberark/secrets-provider-for-k8s#409](https://github.com/cyberark/secrets-provider-for-k8s/pull/409)
- Secrets Provider run in Push-to-File mode can use secret file templates
defined in a volume-mounted ConfigMap.
[cyberark/secrets-provider-for-k8s#393](https://github.com/cyberark/secrets-provider-for-k8s/pull/393)

#### Changed
- Secrets Provider run in Push-to-File mode using a custom secret file template
requires annotation conjur.org/secret-file-format.{secret-group} to be set
to template. This is a breaking change.
[cyberark/secrets-provider-for-k8s#393](https://github.com/cyberark/secrets-provider-for-k8s/pull/393)

#### Fixed
- If the Secrets Provider is run in Push-to-File mode, it no longer errors out
if it finds any pre-existing secret files. This is helpful when the Secrets
Provider is being run multiple times.
[cyberark/secrets-provider-for-k8s#397](https://github.com/cyberark/secrets-provider-for-k8s/pull/397)
- If the Secrets Provider is run in Push-to-File mode, it no longer errors out
if either (a) multiple secret groups use the same secret path, or (b) there
are no secrets that need to be retrieved.
[cyberark/secrets-provider-for-k8s#404](https://github.com/cyberark/secrets-provider-for-k8s/pull/404)

### [cyberark/secretless-broker v1.7.9](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.9) (2022-01-14)

#### Changed
- Use latest version of conjur-authn-k8s-client which supports JWT loging and tracing.
[cyberark/secretless-broker#1446](https://github.com/cyberark/secretless-broker/pull/1446)

### [cyberark/summon v0.9.1](https://github.com/cyberark/summon/releases/tag/v0.9.1) (2021-12-22)

#### Changed
- Update go to 1.17 & switch to github.com/urfave/cli
from github.com/codegangsta/cli
[cyberark/summon#226](https://github.com/cyberark/summon/pull/226)

### [cyberark/summon-conjur v0.6.1](https://github.com/cyberark/summon-conjur/releases/tag/v0.6.1) (2021-12-31)

#### Changed
- Updated Golang to 1.17 and the Conjur API to 0.8.1
[cyberark/summon-#96](https://github.com/cyberark/summon-conjur/pull/96/)
