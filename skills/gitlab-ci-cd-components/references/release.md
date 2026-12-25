# Component Release

- [1. Release Readiness](#1-release-readiness)
  - [1.1. Versioning and Distribution](#11-versioning-and-distribution)
  - [1.2. CI/CD Catalog Publication](#12-cicd-catalog-publication)

## 1. Release Readiness

### 1.1. Versioning and Distribution

1. Release Revision
    > Verify the release revision against the [testing matrix](testing.md#2-testing-matrix). Confirm that a clean consumer project can resolve it.

2. Compatibility
    > Compare public inputs, defaults, job behavior, permissions, outputs, and exit semantics with the previous version. Document migrations and use a major version for breaking changes under semantic versioning.

3. Distribution
    > Confirm that pinned dependencies and distributed images or bundles match the tested artifacts. Verify access with consumer permissions.

4. Documentation
    > Synchronize usage examples, supported versions, release notes, and applicable license and contribution information. Follow the repository's release process.

> [!NOTE]
> Consumers can reference project components by exact tag or commit SHA without catalog publication.

### 1.2. CI/CD Catalog Publication

1. Project Eligibility
    > Verify that the project is enabled as a [catalog resource](https://docs.gitlab.com/ci/components/) and has a description.

2. Tagged Content
    > Check the tagged commit for a root `README.md`, at least one valid component under `templates/`, and complete component and input descriptions.

3. Publication
    > Test the semantic version tag before publishing. Use a CI job with the `release` keyword or, where supported, publish an existing release through the CI/CD Catalog API.

4. Consumer Verification
    > Confirm that the intended version appears in the catalog and resolves from a consumer project.
