# Unreleased Changes
This file documents all changes that have not been released yet

## Generated 2021-07-08

## Table of Contents

- [Unreleased Components](#unreleased-components)
- [Unreleased Changes](#unreleased-changes)

## Unreleased Components

These are the component versions that have yet not been included in the Conjur OSS Suite:

### Conjur Server

- [cyberark/conjur v1.11.7 (2021-06-08)](https://github.com/cyberark/conjur/releases/tag/v1.11.7)
- [cyberark/conjur v1.12.0 (2021-06-25)](https://github.com/cyberark/conjur/releases/tag/v1.12.0)
- [cyberark/conjur @HEAD](https://github.com/cyberark/conjur/compare/v1.12.0...HEAD)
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

- [cyberark/cloudfoundry-conjur-buildpack v2.2.1 (2020-06-24)](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.1)
- [cyberark/conjur-service-broker v1.2.0 (2021-06-09)](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.0)
- [cyberark/conjur-service-broker @HEAD](https://github.com/cyberark/conjur-service-broker/compare/v1.2.0...HEAD)
- [cyberark/conjur-authn-k8s-client v0.20.0 (2021-06-16)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.20.0)
- [cyberark/conjur-authn-k8s-client v0.21.0 (2021-06-25)](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.21.0)
- [cyberark/conjur-authn-k8s-client @HEAD](https://github.com/cyberark/conjur-authn-k8s-client/compare/v0.21.0...HEAD)
- [cyberark/secrets-provider-for-k8s v1.1.4 (2021-06-30)](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.4)

### DevOps Tools

- [cyberark/ansible-conjur-collection @HEAD](https://github.com/cyberark/ansible-conjur-collection/compare/v1.1.0...HEAD)
- [cyberark/ansible-conjur-host-identity @HEAD](https://github.com/cyberark/ansible-conjur-host-identity/compare/v0.3.2...HEAD)
- [cyberark/conjur-puppet @HEAD](https://github.com/cyberark/conjur-puppet/compare/v3.1.0...HEAD)
- [cyberark/terraform-provider-conjur @HEAD](https://github.com/cyberark/terraform-provider-conjur/compare/v0.5.0...HEAD)

### Secretless Broker

- [cyberark/secretless-broker v1.7.4 (2021-06-30)](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.4)
- [cyberark/secretless-broker @HEAD](https://github.com/cyberark/secretless-broker/compare/v1.7.4...HEAD)

### Summon

- [cyberark/summon @HEAD](https://github.com/cyberark/summon/compare/v0.8.4...HEAD)
- [cyberark/summon-conjur v0.5.5 (2021-06-01)](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.5)
- [cyberark/summon-conjur @HEAD](https://github.com/cyberark/summon-conjur/compare/v0.5.5...HEAD)

## Unreleased Changes

The following are changes that have been released in components but not yet released
as part of the OSS Suite:

### [cyberark/conjur v1.11.7](https://github.com/cyberark/conjur/releases/tag/v1.11.7) (2021-06-08)

#### Added
- Enabled authenticators can now be configured via a configuration file, or the
CONJUR_AUTHENTICATORS environment variable.
[cyberark/conjur#2173](https://github.com/cyberark/conjur/issues/2173)
- Trusted Proxies can now be configured with a configuration file or by setting
the CONJUR_TRUSTED_PROXIES environment variable.
[cyberark/conjur#2168](https://github.com/cyberark/conjur/issues/2168)
- Added conjurctl configuration show command to print the Conjur configuration
values and the sources they are loaded from.
[cyberark/conjur#2169](https://github.com/cyberark/conjur/issues/2169)
- Added conjurctl configuration apply command restart the Conjur process and
pick up changes to the configuration file.
[cyberark/conjur#2171](https://github.com/cyberark/conjur/issues/2171)

#### Fixed
- Fix bug where running conjurctl server or conjurctl account create with
passwords that contain ,s sent via stdin raised an error.
[cyberark/conjur#2159](https://github.com/cyberark/conjur/issues/2159)
- Update the default keepalive timeout for puma to be longer than most common proxy and load balancers.
Previously, the load balancer in front of Conjur would commonly have a longer timeout than the
server itself, which can lead to Conjur closing connections even as there are pending requests and
the proxy returning 502 errors to the client.
[PR cyberark/conjur#2191](https://github.com/cyberark/conjur/pull/2191)

#### Security
- Upgrade Rails to 5.2.5 to resolve CVE-2021-22885
[cyberark/conjur#2149](https://github.com/cyberark/conjur/issues/2149)
- Upgrade Nokogiri to 1.11.5 to resolve
[GHSA-7rrm-v45f-jp64](https://github.com/advisories/GHSA-7rrm-v45f-jp64).
- Upgrade Puma to 4.3.8 to resolve
[CVE-2021-29509](https://nvd.nist.gov/vuln/detail/CVE-2021-29509).
- Upgrade Bundler to 2.2.18 to resolve
[CVE-2020-36327](https://nvd.nist.gov/vuln/detail/CVE-2020-36327).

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

### [cyberark/conjur-cli v6.2.4](https://github.com/cyberark/conjur-cli/releases/tag/v6.2.4) (2021-07-01)

#### Changed
- Upgraded conjur-api dependency to 5.3.5.
[cyberark/conjur-cli#310](https://github.com/cyberark/conjur-cli/issues/310)

### [cyberark/cloudfoundry-conjur-buildpack v2.2.1](https://github.com/cyberark/cloudfoundry-conjur-buildpack/releases/tag/v2.2.1) (2020-06-24)

#### Fixed
- Fixed scrambled error messages (e.g. with invalid line numbers) that were
generated whenever the Cloudfoundry Buildpack encountered errors while
parsing environment variable settings after retrieving secrets variables
from Conjur.
[cyberark/cloudfoundry-conjur-buildpack#120](https://github.com/cyberark/cloudfoundry-conjur-buildpack/issues/120)

### [cyberark/conjur-service-broker v1.2.0](https://github.com/cyberark/conjur-service-broker/releases/tag/v1.2.0) (2021-06-09)

#### Added
- Service Broker API spec 2.15 and above provide organization_name and space_name.
If these are available, they are added as annotations on the organization and space policies
that are created in Conjur. Note that this requires Conjur Open Source v1.3.7+ and Conjur
Enterprise (formerly Dynamic Access Provider) v11.3.0+; prior to these versions, Conjur
did not support adding annotations to policy resources.
[cyberark/conjur-service-broker#238](https://github.com/cyberark/conjur-service-broker/issues/238)

#### Security
- Updated puma to 5.3.1 to resolve GHSA-q28m-8xjw-8vr5
[cyberark/conjur-service-broker#246](https://github.com/cyberark/conjur-service-broker/issues/246)
- Updated nokogiri to 1.11.5 to resolve GHSA-7rrm-v45f-jp64
[cyberark/conjur-service-broker#246](https://github.com/cyberark/conjur-service-broker/issues/246)
- Updated rails packages (activesupport, railties, actionview) to 5.2.4.6 to resolve CVE-2021-22885
[cyberark/conjur-service-broker#241](https://github.com/cyberark/conjur-service-broker/issues/241)

### [cyberark/conjur-authn-k8s-client v0.20.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.20.0) (2021-06-16)

#### Changed
- The CAKC048 log message now shows the release version for release builds
and no longer includes the git commit hash in the log output.
[cyberark/conjur-authn-k8s-client#196](https://github.com/cyberark/conjur-authn-k8s-client/issues/196)
- RH base image is now ubi8/ubi instead of rhel7/rhel.
[cyberark/conjur-authn-k8s-client#324](https://github.com/cyberark/conjur-authn-k8s-client/pull/324)

#### Fixed
- Fixes bug in error handling within the VerifyFileExists method that resulted in a
panic when the error from os.Stat was not ErrNotExist. The fix includes introducing
the CAKC058 error and log message for a file permissions error and theCAKC059 error
and log message for when the path to a file exists but is not a regular file.
[cyberark/conjur-authn-k8s-client#252](https://github.com/cyberark/conjur-authn-k8s-client/issues/252)

### [cyberark/conjur-authn-k8s-client v0.21.0](https://github.com/cyberark/conjur-authn-k8s-client/releases/tag/v0.21.0) (2021-06-25)

#### Added
- Introduces the conjur-config-cluster-prep and conjur-config-namespace-prep Helm charts.
Together these charts simplify the deployment of Conjur-authenticated applications as part of
the [Simplified Client Configuration](https://github.com/cyberark/conjur-authn-k8s-client/blob/master/design/simple-client-configuration.md) feature.
[cyberark/conjur-authn-k8s-client#232](https://github.com/cyberark/conjur-authn-k8s-client/issues/232)
[cyberark/conjur-authn-k8s-client#249](https://github.com/cyberark/conjur-authn-k8s-client/issues/249)

### [cyberark/secrets-provider-for-k8s v1.1.4](https://github.com/cyberark/secrets-provider-for-k8s/releases/tag/v1.1.4) (2021-06-30)

#### Changed
- Update RH base image to ubi8/ubi instead of rhel7/rhel.
[PR cyberark/secrets-provider-for-k8s#328](https://github.com/cyberark/secrets-provider-for-k8s/pull/328)

### [cyberark/secretless-broker v1.7.4](https://github.com/cyberark/secretless-broker/releases/tag/v1.7.4) (2021-06-30)

#### Changed
- Update RH base image to ubi8/ubi instead of rhel7/rhel.
[PR cyberark/secretless-broker#1411](https://github.com/cyberark/secretless-broker/pull/1411)

### [cyberark/summon-conjur v0.5.5](https://github.com/cyberark/summon-conjur/releases/tag/v0.5.5) (2021-06-01)

#### Security
- Update golang.org/x/crypto to address CVE-2020-29652.
[PR cyberark/summon-conjur#84](https://github.com/cyberark/summon-conjur/pull/84)
