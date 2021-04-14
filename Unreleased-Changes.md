# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-04-14

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.4 (2021-03-09)](https://github.com/cyberark/conjur/releases/tag/v1.11.4)
- [cyberark/conjur v1.11.5 (2021-04-05)](https://github.com/cyberark/conjur/releases/tag/v1.11.5)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.11.5...HEAD)
- [cyberark/conjur-oss-helm-chart v2.0.4 (2021-04-12)](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.4)
- [cyberark/conjur-oss-helm-chart @HEAD](https://github.com/cyberark/conjur-oss-helm-chart/compare/v2.0.4...HEAD)

### Conjur SDK

- [cyberark/conjur-cli @HEAD](https://github.com/cyberark/conjur-cli/compare/v6.2.3...HEAD)
- [cyberark/conjur-api-dotnet @HEAD](https://github.com/cyberark/conjur-api-dotnet/compare/v2.0.0...HEAD)
- [cyberark/conjur-api-go @HEAD](https://github.com/cyberark/conjur-api-go/compare/v0.7.1...HEAD)
- [cyberark/conjur-api-java @HEAD](https://github.com/cyberark/conjur-api-java/compare/v3.0.2...HEAD)
- [cyberark/conjur-api-python3 v7.0.1 (2020-04-12)](https://github.com/cyberark/conjur-api-python3/releases/tag/v7.0.1)
- [cyberark/conjur-api-ruby @HEAD](https://github.com/cyberark/conjur-api-ruby/compare/v5.3.4...HEAD)

### Platform Integrations

- [cyberark/cloudfoundry-conjur-buildpack @HEAD](https://github.com/cyberark/cloudfoundry-conjur-buildpack/compare/v2.2.0...HEAD)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.1.5...HEAD)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.19.1...HEAD)
- [cyberark/secrets-provider-for-k8s @HEAD](https://github.com/cyberark/secrets-provider-for-k8s/compare/v1.1.3...HEAD)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.4.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.3...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.3...HEAD)
- [cyberark/summon-conjur v0.5.4 (2021-03-16)](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.4)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.4...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.4](https://github.com/cyberark/conjur/releases/tag/v1.11.4) (2021-03-09)

#### Security
- Updated Rails to 5.2.4.5 to address CVE-2021-22880.
[cyberark/conjur#2056](https://github.com/cyberark/conjur/issues/2056)

### [cyberark/conjur v1.11.5](https://github.com/cyberark/conjur/releases/tag/v1.11.5) (2021-04-05)

#### Added
- conjurctl server and conjurctl account create allow the operator to specify
the admin user's password via STDIN by providing the --password-from-stdin switch.
[cyberark/conjur#2043](https://github.com/cyberark/conjur/issues/2043)
- conjurctl account create now allows the operator to specify the account name via
the --name flag. We recommend using this explicit flag when using the --password-from-stdin
option so that commands are explicit and more readable.
[cyberark/conjur#2043](https://github.com/cyberark/conjur/issues/2043)
- /whoami API endpoint now produces audit events.
[cyberark/conjur#2052](https://github.com/cyberark/conjur/issues/2052)
- When a user checks permissions of a non-existing role or a non-existing resource,
Conjur now audits a failure message.
[cyberark/conjur#2059](https://github.com/cyberark/conjur/issues/2059)

#### Changed
- The secrets batch retrieval endpoint now refers to the Accept-Encoding
header rather than Accept to determine the response encoding.
[cyberark/conjur#2065](https://github.com/cyberark/conjur/pull/2065)
- When trying to fetch a missing or empty secret, a proper error message is now
returned.
[cyberark/conjur#2023](https://github.com/cyberark/conjur/issues/2023)
- Login and authentication error stack traces are printed to the log at the
default INFO level. Previously, users had to restart their servers with
CONJUR_LOG_LEVEL=debug to get meaningful log messages that diagnosed
configuration or enablement errors; with this change, server logs will be
clearer about login or authentication errors and will include minimal stack
traces.
[cyberark/conjur#2080](https://github.com/cyberark/conjur/issues/2080)
- Conjur base image updated to v1.0.1.
[PR cyberark/conjur#2088](https://github.com/cyberark/conjur/pull/2088)

#### Fixed
- Secrets batch request with blank variable names, now returns Error 422
Unprocessable Entity.
[cyberark/conjur#2083](https://github.com/cyberark/conjur/issues/2083)

### [cyberark/conjur-oss-helm-chart v2.0.4](https://github.com/cyberark/conjur-oss-helm-chart/releases/tag/v2.0.4) (2021-04-12)

#### Added
- Support for deploying Conjur OSS to OpenShift 4.6. With the automated tests added in
[conjurdemos/kubernetes-conjur-demo#110](https://github.com/conjurdemos/kubernetes-conjur-demo/issues/110),
this helm chart now has [Trusted](https://github.com/cyberark/community/blob/master/Conjur/conventions/certification-levels.md#trusted)
support for OpenShift.
[cyberark/conjur-oss-helm-chart#140](https://github.com/cyberark/conjur-oss-helm-chart/issues/140)

#### Changed
- The default Postgres server version is incremented to 10.16 from 10.15. [Postgres 10.16](https://www.postgresql.org/docs/10/release-10-16.html)
- The default Conjur version is incremented to 1.11.5.
[cyberark/conjur-oss-helm-chart#149](https://github.com/cyberark/conjur-oss-helm-chart/issues/149)

### [cyberark/conjur-api-python3 v7.0.1](https://github.com/cyberark/conjur-api-python3/releases/tag/v7.0.1) (2020-04-12)

#### Added
- The CLI has promoted to GA. The SDK still remains a community level project.
- The host method 'rotate-api-key' is now available in CLI and SDK to manage hosts
[cyberark/conjur-api-python3#101](https://github.com/cyberark/conjur-api-python3/issues/101)
- The user methods 'rotate-api-key' and 'change-password' are now available in CLI and SDK to manage users
[cyberark/conjur-api-python3#101](https://github.com/cyberark/conjur-api-python3/issues/101)
- Previous versions of a variable/secret can now be retrieved. This is available in both CLI and SDK
[cyberark/conjur-api-python3#151](https://github.com/cyberark/conjur-api-python3/issues/151)
- The list flag constraints are now available in both CLI and SDK to filter resource results
[cyberark/conjur-api-python3#128](https://github.com/cyberark/conjur-api-python3/issues/91)
- The login\logout methods are now available in CLI to login and out of the CLI
[cyberark/conjur-api-python3#128](https://github.com/cyberark/conjur-api-python3/issues/128)
- The init method is now available in CLI to initialize the CLI with the Conjur server
[cyberark/conjur-api-python3#89](https://github.com/cyberark/conjur-api-python3/issues/89)

#### Changed
- The CLI and SDK now use a system's native credential store to save credentials instead of a netrc file by default.
If a store is not available, the credentials will be saved to the netrc as a fallback. [cyberark/conjur-api-python3#NO]()
- The CLI/SDK package pushed to Pypi has changed from conjur-client to conjur. [cyberark/conjur-api-python3#NO]()
- The .conjurrc parameters have been renamed from account to conjur_account and from appliance_url to conjur_url.
Additionally, the plugins parameter has been removed. This is a breaking change for users who generate their own
.conjurrc file for use in the SDK and will need to update accordingly.
[cyberark/conjur-api-python3#206](https://github.com/cyberark/conjur-api-python3/issues/206)
- Policy functions apply_policy_file and delete_policy_file have been replaced with load_policy_file and
update_policy_file respectively. This is a breaking change and users who import the SDK will need to update
these references in their projects [cyberark/conjur-api-python3#112](https://github.com/cyberark/conjur-api-python3/issues/112)
- CLI command UX has been improved according to UX guidelines
[cyberark/conjur-api-python3#132](https://github.com/cyberark/conjur-api-python3/issues/132)
See [design guidelines](https://ljfz3b.axshare.com/#id=x8ktq8&p=conjur_help__init&g=1)
- Update help screens according to [these guidelines](https://ljfz3b.axshare.com/#id=yokln4&p=conjur_main_help&g=1).
[cyberark/conjur-api-python3#92](https://github.com/cyberark/conjur-api-python3/issues/92)
- Directory structure has been refactored. See [design document](https://github.com/cyberark/conjur-api-python3/blob/master/design/general_refactorings.md) for more details.
This is a breaking change. Users who import the SDK in their projects should change their import statement from
from conjur.client import Client to from conjur.api import Client
[cyberark/conjur-api-python3#121](https://github.com/cyberark/conjur-api-python3/issues/121)

### [cyberark/summon-conjur v0.5.4](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.4) (2021-03-16)

#### Added
- Update conjur-api-go dependency to v0.7.1.
- Preliminary support for building Solaris binaries.
[cyberark/summon-conjur#67](https://github.com/cyberark/summon-conjur/issues/67)

#### Fixed
- Verbose debug output with the -v flag, silently lost in v0.5.3 due to changes
to the logging interface in
[conjur-api-go](https://github.com/cyberark/conjur-api-go), is reintroduced.
[cyberark/summon-conjur#77](https://github.com/cyberark/summon-conjur/issues/77)
