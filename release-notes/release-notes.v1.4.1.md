## What's Changed

Release notes for the **1.4.1** release.

This is a maintenance release. It contains no functional changes to the library and no changes to the
format used to persist events in the Spring Modulith event publication log.

## Dependency Updates

### Spring Boot 4.2.1

The library is now built and tested against Spring Boot 4.2.1 (up from 4.2.0). Spring Modulith stays
on 2.2.0 and Spring Cloud on 2025.1.0.

## Upgrade Notes

No changes are needed when upgrading from 1.4.0. When upgrading from 1.3.x, follow the
[1.4.0 upgrade notes](https://github.com/ZenWave360/spring-modulith-events-spring-cloud-stream/releases/tag/v1.4.0)
about incomplete event publications.

## Internal

- Releases are now also published to the `zenwave360/maven-releases` repository.
- Maven Central uploads include only the md5 and sha1 checksums.
- CI: dependency update workflows retry failed downloads and fail on empty version lists.

**Full Changelog**: https://github.com/ZenWave360/spring-modulith-events-spring-cloud-stream/compare/v1.4.0...v1.4.1
