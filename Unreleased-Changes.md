# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-02-11

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.2 (2021-02-02)](https://github.com/cyberark/conjur/releases/tag/v1.11.2)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.2...HEAD)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.3...HEAD)

### Conjur SDK

- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go v0.7.0 (2021-02-10)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 @HEAD](https://github.com/cyberark/conjur-api-python3/compare/v0.1.1...HEAD)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/conjur-authn-k8s-client v0.19.1 (2021-02-08)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.1)
- [cyberark/secrets-provider-for-k8s v1.1.2 (2020-01-29)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.2)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.2...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.2 (2020-02-05)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.2)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.2...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.3...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.2](https://github.com/cyberark/conjur/releases/tag/v1.11.2) (2021-02-02)

#### Added
- New edge-tagged images are published to DockerHub on every master branch
build.
[cyberark/conjur#1617](https://github.com/cyberark/conjur/issues/1617)

#### Changed
- Conjur images are updated to use pinned versions of the public base images.
Users can now determine exactly which dependencies in the
[Conjur Base Image](https://github.com/cyberark/conjur-base-image) project
are included in their Conjur image.
[cyberark/conjur#1974](https://github.com/cyberark/conjur/issues/1974)
- When [batch secret retrieval](https://docs.conjur.org/Latest/en/Content/Developer/Conjur_API_Batch_Retrieve.htm)
requests are sent with an Accept: base64 header, the secret values in
the response will all be Base64-encoded. Sending requests with this header
allows users to retrieve binary secrets encoded in Base64.
[cyberark/conjur#1962](https://github.com/cyberark/conjur/issues/1962)
- Conjur now verifies that the offset parameter is a valid integer value.
The GET /resources request will fail if offset is not an integer greater
than or equal to 0.
[cyberark/conjur#1997](https://github.com/cyberark/conjur/issues/1997)

#### Fixed
- Conjur now raises a proper error if the service-id param is missing in an
authentication request for the OIDC authenticator.
[cyberark/conjur#2004](https://github.com/cyberark/conjur/issues/2004)
- Requests with empty body and application/json Content-Type Header will now
return 400 error instead of 500 error.
[cyberark/conjur#1968](https://github.com/cyberark/conjur/issues/1968)
- Users no longer receive 500 errors when loading policy after performing
database backup and restore.
[cyberark/conjur#1948](https://github.com/cyberark/conjur/issues/1948)
- The audit endpoint no longer incorrectly reports a 404 Not Found response
when the resource ID used for retrieving audit events includes a period (.).
With this change, the audit endpoint is now consistent with how other Conjur
endpoints handle unencoded periods in resource IDs.
[cyberark/conjur#2001](https://github.com/cyberark/conjur/issues/2001)
- Attempts to retrieve binary secret data in a
[batch secret retrieval request](https://docs.conjur.org/Latest/en/Content/Developer/Conjur_API_Batch_Retrieve.htm)
without using the Accept: base64 header now returns a message with the 500
response to explain that improper secret encoding is the cause of the error.
[cyberark/conjur#1962](https://github.com/cyberark/conjur/issues/1962)
- GET /resources request with non-numeric delimiter (limit or offset) now
returns Error 422 Unprocessable Entity instead of Error 500.
[cyberark/conjur#1997](https://github.com/cyberark/conjur/issues/1997)
- POST /host_factory_tokens request with invalid ip address or CIDR range of
cidr parameter now returns Error 422 Unprocessable Entity instead of Error 500.
[cyberark/conjur#2011](https://github.com/cyberark/conjur/issues/2011)

#### Security
- Kubernetes authenticator certificate injection process now performs certificate
verification to prevent MitM attacks.
[Security Bulletin](https://github.com/cyberark/conjur/security/advisories/GHSA-hvhv-f953-rwmv)

### [cyberark/conjur-api-go v0.7.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.7.0) (2021-02-10)

#### Added
- RetrieveBatchSecretsSafe method which allows the user to specify use of the Accept: base64
header in batch retrieval requests. This allows for the retrieval of binary secrets from Conjur.
[cyberark/conjur-api-go#88](https://github.com/cyberark/conjur-api-go/issues/88)

#### Changed
- Updated Go versions to 1.15

### [cyberark/conjur-authn-k8s-client v0.19.1](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.19.1) (2021-02-08)

#### Changed
- The Authenticate method now parses the authentication response and writes it
to the token file, without the need to call ParseAuthenticationResponse.
This change breaks the API.
[cyberark/conjur-authn-k8s-client#180](https://github.com/cyberark/conjur-authn-k8s-client/issues/180)
- The project Golang version is updated from the end-of-life v1.12 to the latest
version v1.15.
[cyberark/conjur-authn-k8s-client#206](https://github.com/cyberark/conjur-authn-k8s-client/issues/206)
- Improve the error message raised when the username doesn't include the host/ prefix
[cyberark/conjur-authn-k8s-client#212](https://github.com/cyberark/conjur-authn-k8s-client/pull/212)

### [cyberark/secrets-provider-for-k8s v1.1.2](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.2) (2020-01-29)

#### Added
- Support for OpenShift 4.5.
[cyberark/secrets-provider-for-k8s#265](https://github.com/cyberark/secrets-provider-for-k8s/issues/265)

#### Deprecated
- Support for OpenShift 3.9 and 3.10 is officially removed as of this release.
[cyberark/secrets-provider-for-k8s#265](https://github.com/cyberark/secrets-provider-for-k8s/issues/265)

#### Fixed
- The Secrets Provider helm templates are updated to correctly refer to
Release.Namespace instead of Release.namespace. Previously, the namespace
value wasn't being interpolated correctly because its name is case sensitive.
[cyberark/secrets-provider-for-k8s#290](https://github.com/cyberark/secrets-provider-for-k8s/issues/290)

#### Security
- Updated gogo/protobuf to v1.3.2 to address CVE-2021-3121.
[cyberark/secrets-provider-for-k8s#285](https://github.com/cyberark/secrets-provider-for-k8s/pull/285)

### [cyberark/secretless-broker v1.7.2](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.2) (2020-02-05)

#### Added
- Support for OpenShift 4.3 and 4.5.
[conjurdemos/kubernetes-conjur-demo#122](https://github.com/conjurdemos/kubernetes-conjur-demo/issues/122)

#### Deprecated
- Support for OpenShift 3.9 and 3.10 is removed in this release.
[conjurdemos/kubernetes-conjur-demo#122](https://github.com/conjurdemos/kubernetes-conjur-demo/issues/122)

#### Fixed
- Automatic endpoint discovery for the AWS connector was updated to address two
bugs where (1) the request host header was not being updated to the discovered
endpoint, and (2) the request modification was being done after signing the
request which would result in a failing integrity check.
[cyberark/secretless-broker#1369](https://github.com/cyberark/secretless-broker/issues/1369)
