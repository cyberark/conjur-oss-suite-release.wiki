# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2023-03-01

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.19.1 (2022-12-08)](https://github.com/cyberark/conjur/releases/tag/v1.19.1)
- [cyberark/conjur v1.19.2 (2022-01-13)](https://github.com/cyberark/conjur/releases/tag/v1.19.2)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.19.2...HEAD)
- [cyberark/conjur-openapi-spec @HEAD](https://github.com/cyberark/conjur-openapi-spec/compare/v5.3.0...HEAD)

### Conjur SDK

- [cyberark/conjur-cli-go v8.0.1 (2023-02-15)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.1)
- [cyberark/conjur-cli-go v8.0.2 (2023-02-16)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.2)
- [cyberark/conjur-cli-go v8.0.3 (2023-02-21)](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.3)
- [cyberark/conjur-cli-go @HEAD](https://github.com/cyberark/conjur-cli-go/compare/v8.0.3...HEAD)
- [cyberark/conjur-api-go v0.11.0 (2023-02-28)](https://github.com/cyberark/conjur-api-go/releases/tag/v0.11.0)
- [cyberark/conjur-api-java v3.0.4 (2023-02-27)](https://github.com/cyberark/conjur-api-java/releases/tag/v3.0.4)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.4.0...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.6...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.7...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.24.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.4.6 (2023-01-26)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.6)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.4.6...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur v0.6.5 (2022-11-30)](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.5)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.6.5...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.16 (2022-12-27)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.16)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.16...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.9.5...HEAD)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.6.4...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.19.1](https://github.com/cyberark/conjur/releases/tag/v1.19.1) (2022-12-08)

#### Added
- Provides support for PKCE in the OIDC Authenticator code redirect workflow.
This is enabled by default. If needed, it can be disabled using the
CONJUR_FEATURE_PKCE_SUPPORT_ENABLED feature flag.
[cyberark/conjur#2678](https://github.com/cyberark/conjur/pull/2678)
- OIDC Authenticator can now be configured to distribute access tokens with a
custom time-to-live.
[cyberark/conjur#2683](https://github.com/cyberark/conjur/pull/2683)
- List members request (GET /roles/conjur/{kind}/{identifier}?members) now produce audit events.
[cyberark/conjur#2691](https://github.com/cyberark/conjur/pull/2691)
- Show resource request (GET /resources/:account/:kind/*identifier) now produce audit events.
[cyberark/conjur#2695](https://github.com/cyberark/conjur/pull/2695)
- List memberships request (GET /roles/:account/:kind/*identifier?memberships) now produce audit events.
[cyberark/conjur#2693](https://github.com/cyberark/conjur/pull/2693)

#### Fixed
- Previously, if an OIDC authenticator was configured with a Status webservice,
the OIDC provider endpoint would include duplicate OIDC authenticators. This change resolves ONYX-25530.
[cyberark/conjur#2678](https://github.com/cyberark/conjur/pull/2678)
- Allows V2 OIDC authenticators to be checked through the authenticator status
endpoint.  This change resolves ONYX-25531.
[cyberark/conjur#2692](https://github.com/cyberark/conjur/pull/2692)
- Previously, if an OIDC provider endpoint was incorrect, the provider list endpoint
would raise an exception. This change resolves ONYX-30387
[cyberark/conjur#2688](https://github.com/cyberark/conjur/pull/2688)

#### Security
- Update loofah to 2.19.1 for CVE-2022-23514, CVE-2022-23515 and CVE-2022-23516 (all Not Vulnerable)
and rails-html-sanitizr to 1.4.4 for CVE-2022-23517, CVE-2022-23518, CVE-2022-23519, and CVE-2022-23520 (Not vulnerable)
[cyberark/conjur#2686](https://github.com/cyberark/conjur/pull/2686)
- Updated nokogiri in root and docs Gemfile.lock files to resolve GHSA-qv4q-mr5r-qprj
[cyberark/conjur#2684](https://github.com/cyberark/conjur/pull/2684)

### [cyberark/conjur v1.19.2](https://github.com/cyberark/conjur/releases/tag/v1.19.2) (2022-01-13)

#### Fixed
- Previously, including limit or offset parameters to a resource list request
resulted in the returned list being unexpectedly sorted. Now, all resource list
request results are sorted by resource ID.
[cyberark/conjur#2702](https://github.com/cyberark/conjur/pull/2702)

#### Security
- Upgraded Rails to 6.1.7.1 to resolve CVE-2023-22794 (not vulnerable)
[cyberark/conjur#2703](https://github.com/cyberark/conjur/pull/2703)

### [cyberark/conjur-cli-go v8.0.1](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.1) (2023-02-15)

#### Added
- Update Hostfactory help as the fully qualified hostfactory name is no longer required.
[cyberark/conjur-cli-go#104](https://github.com/cyberark/conjur-cli-go/pull/104)

### [cyberark/conjur-cli-go v8.0.2](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.2) (2023-02-16)

#### Fixed
- Fix default value of hostfactory tokens create --cidr parameter.
[cyberark/conjur-cli-go#105](https://github.com/cyberark/conjur-cli-go/pull/105)

### [cyberark/conjur-cli-go v8.0.3](https://github.com/cyberark/conjur-cli-go/releases/tag/v8.0.3) (2023-02-21)

#### Added
- Added Transition guide from the Docker based CLI
[cyberark/conjur-cli-go#86](https://github.com/cyberark/conjur-cli-go/pull/86)

#### Fixed
- Fix rotating api key of the logged-in user
[cyberark/conjur-cli-go#107](https://github.com/cyberark/conjur-cli-go/pull/107)
- Support fully- and partially-qualified IDs for API key rotation
[cyberark/conjur-cli-go#111](https://github.com/cyberark/conjur-cli-go/pull/111)

### [cyberark/conjur-api-go v0.11.0](https://github.com/cyberark/conjur-api-go/releases/tag/v0.11.0) (2023-02-28)

#### Added
- Added support for Conjur's LDAP authenticator
[cyberark/conjur-api-go#141](https://github.com/cyberark/conjur-api-go/pull/141)
- Added support for Conjur's OIDC authenticator
[cyberark/conjur-api-go#144](https://github.com/cyberark/conjur-api-go/pull/144)
- Added CONJUR_AUTHN_JWT_TOKEN to support authenticating via authn-jwt with the contents of a JSON Web Token (JWT) [cyberark/conjur-api-go#143](https://github.com/cyberark/conjur-api-go/pull/140)
- Added new API method CheckPermissionForRole
[cyberark/conjur-api-go#153](https://github.com/cyberark/conjur-api-go/pull/153)

#### Changed
- Resource IDs can now be partially-qualified, adhering to the form
[<account>:]<kind>:<identifier>.
[cyberark/conjur-api-go#153](https://github.com/cyberark/conjur-api-go/pull/153)
- User and Host IDs passed to their respective API key rotation functions can
now be fully-qualified, adhering to the form [[<account>:]<kind>:]<identifier>.
[cyberark/conjur-api-go#166](https://github.com/cyberark/conjur-api-go/pull/166)
- The Hostfactory id is no longer required to be a fully qualified id.
[cyberark/conjur-api-go#164](https://github.com/cyberark/conjur-api-go/pull/164)

#### Removed
- Remove all usage of Conjur v4
[cyberark/conjur-api-go#139](https://github.com/cyberark/conjur-api-go/pull/139)

#### Security
- Upgrade gopkg.in/yaml.v3 indirect dependencies to v3.0.1 and Dockerfile to golang:1.19.5
[cyberark/conjur-api-go#158](https://github.com/cyberark/conjur-api-go/pull/158)

### [cyberark/conjur-api-java v3.0.4](https://github.com/cyberark/conjur-api-java/releases/tag/v3.0.4) (2023-02-27)

#### Security
- Update Dockerfile base images, bump Apache cxf to 3.5.5
[cyberark/conjur-api-java#113](https://github.com/cyberark/conjur-api-java/issues/113)

### [cyberark/secrets-provider-for-k8s v1.4.6](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.4.6) (2023-01-26)

#### Security
- Updated replace statements in go.mod to remove vulnerable versions of golang.org/x/net
[cyberark/secrets-provider-for-k8s#496](https://github.com/cyberark/secrets-provider-for-k8s/pull/496)

### [cyberark/terraform-provider-conjur v0.6.5](https://github.com/cyberark/terraform-provider-conjur/releases/tag/v0.6.5) (2022-11-30)

#### Changed
- Added support for Conjur Cloud by appending appliance_url with /api [cyberark/terraform-provider-conjur#115](https://github.com/cyberark/terraform-provider-conjur/pull/115)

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
