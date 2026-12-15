# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## Unreleased

### 🛡️ Security notices
- Upgrade Go from 1.26.6 to 1.27.5 in gojmx and the build images
- Bump golang.org/x/crypto from 0.52.0 to 0.56.0 in /gojmx (CVE-2026-56854, CVE-2026-56855, CVE-2026-78662)
- Bump github.com/klauspost/compress from 1.18.7 to 1.20.2 in /gojmx (CVE-2026-116591)
- Bump go.opentelemetry.io/otel/sdk and otel/trace from 1.43.0 to 1.47.0 in /gojmx (CVE-2026-128085, CVE-2026-81870)
- Bump github.com/moby/sys/user from 0.4.1 to 0.5.1 in /gojmx (CVE-2026-135844)

## v2.16.0 - 2026-11-04

### 🐞 Bug fixes
- Bump org.testcontainers:testcontainers from 1.16.0 to 1.21.4 in pom.xml and pom-fips.xml so tests can talk to recent Docker Engine versions (minimum API version raised)

### 🛡️ Security notices
- Bump httpclient5 from 5.6.3 to 5.6.4 in pom.xml to align with pom-fips.xml (CVE-2026-71290)

### 🚀 Enhancements
- gojmx looks for the nrjmx executable next to the running program before falling back to the OS default. `NR_JMX_TOOL` keeps precedence.

## v2.15.0 - 2026-09-16

### 🛡️ Security notices
- Pin httpcore5 to 5.4.3, httpclient5 to 5.6.4 to address CVE-2026-54399, CVE-2026-54428 and CVE-2026-64607

## v2.14.0 - 2026-09-09

### 🛡️ Security notices
- Bump github.com/apache/thrift from 0.21.0 to 0.24.0 in /gojmx (CVE-2026-43871, CVE-2026-41602)
- Bump org.apache.thrift:libthrift from 0.21.0 to 0.24.0 in pom.xml and pom-fips.xml (CVE-2026-43871, CVE-2026-43869)
- Bump junit:junit from 4.12 to 4.13.2 in pom.xml and pom-fips.xml (CVE-2020-15250)
- Bump org.eclipse.jetty:jetty-server/jetty-io/jetty-webapp from 10.0.10 to 10.0.25 in test-server/pom.xml (CVE-2024-7708, CVE-2024-8184, CVE-2023-26048, CVE-2023-26049).
- Upgrade Go from 1.25.6 to 1.26.6

## v2.13.0 - 2026-07-14

### 🛡️ Security notices
- Bump testcontainers-go from 0.35.0 to 0.43.0 in /gojmx, migrating off the deprecated `github.com/docker/docker` module to `github.com/moby/moby` (CVE-2026-34040, CVE-2026-41567, CVE-2026-42306). These are test-only transitive dependencies of `gojmx` and are not shipped in the library.
- Bump golang.org/x/crypto from 0.51.0 to 0.52.0 in /gojmx
- Bump go.opentelemetry.io/otel/sdk from 1.40.0 to 1.43.0 in /gojmx (CVE-2026-39883)

### 🚀 Enhancements
- Upgraded Go from 1.24.6 to 1.25.6

## v2.12.0 - 2026-03-11

### 🛡️ Security notices
- Bump go.opentelemetry.io/otel/sdk from 1.32.0 to 1.40.0 in /gojmx

## v2.11.0 - 2026-03-04

### 🛡️ Security notices
- update org.apache.commons.commons-lang3 to 3.18.0

## v2.10.2 - 2025-10-08

### 🐞 Bug fixes
- Add FIPS compliance rpm packages for nrjmx

## v2.10.0 - 2025-08-26

### 🚀 Enhancements
- Upgraded golang version to v1.24.6
- Switched to Windows 2025 runners

### 🐞 Bug fixes
- Fix publishing FIPS compliant nrjmx packages
- Added name and version to pom files

## v2.8.0 - 2025-04-23

### 🚀 Enhancements
- Add FIPS compliance packages for nrjmx

## v2.7.1 - 2025-04-02

### 🐞 Bug fixes
- Upgraded golang.org/x/net to v0.35.0

## v1.5.3 - 2020-09-14

### 🚀 Enhancements
- Removed `org.yaml` unused bundled dependency. This will reduce the size of the JAR file.
- Upgraded `jmxterm` to v1.0.2 (fixes a vulnerability in bundled jar)

## v1.5.2 - 2019-11-18

### 🐞 Bug fixes
- Install `jmxterm` in `/usr/lib/nrjmx` for deb packages.

## v1.5.1 - 2019-11-15

### 🐞 Bug fixes
- Install `jmxterm` in `/usr/bin` for deb packages.

## v1.5.0 - 2019-11-15

### 🚀 Enhancements
- Build JMXFetcher from full connection URL
- Set debug log entry on nice log lvl to be shown only for verbose mode
- Clean up cmd execution log entries
- Support custom connectors
- Increase test timeout to build on slow boxes
- Java version file
- Windows build
- Include `jmxterm` for troubleshooting queries within mvn packaging for tarball, deb, and rpm

## v1.4.1 - 2019-10-01

### 🐞 Bug fixes
- Fixed issue when parsing float NaN values.

## v1.4.0 - 2019-09-18

### 🐞 Bug fixes
- Upgrade project target to Java 1.8 and allow using a different Java version than the default one by configuring JAVA_HOME or NRIA_JAVA_HOME environment variables.

## v1.3.1 - 2019-06-17

### 🚀 Enhancements
- (Linux-only) tar.gz packaging as an alternative to the current package managers

## v1.3.0 - 2019-06-17

### 🚀 Enhancements
- Non standard (`jmxrmi`) URI path support via `-uriPath` argument.
- JBoss remoting v3 support for JBoss Domain-mode as default and Standalone-mode optionally.

## v1.2.1 - 2019-06-04

### 🐞 Bug fixes
- Fixed SSL connection with keyStore and trustStore 

## v1.1.2 - 2019-03-18

### 🚀 Enhancements
- Added remote argument for JMX remote connections

## v1.0.2 - 2018-09-12

### 🚀 Enhancements
- Catch all exceptions

## v1.0.0 - 2017-07-21

### 🚀 Enhancements
- Initial release
