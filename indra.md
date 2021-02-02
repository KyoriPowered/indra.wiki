The base plugin applies the following settings:

- Adds a `sonatypeSnapshots()` [repository extension](#repository-extensions) for the Sonatype OSS snapshots repository.
- Enforces `UTF-8` encoding for source code and Javadoc
- Applies all list options and generate method parameter names in bytecode
- Applies the `release`, `sourceCompatibility`, and `targetCompatibility` options for a chosen Java target (configured in the extension)
- Instructs all `Test` tasks to use JUnit5
- Generates source and javadoc jars
- Makes builds more reproducible by configuring archive tasks to discard file timestamps and use reproducible file order
- Adds the `java` `SoftwareComponent` to the [[publishing plugin|indra-publishing]]'s managed publication
- Auto-links Javadoc to the target Java release's API documentation

## `indra` extension properties

Property                                     | Description                                                    | Default
-------------------------------------------- | -------------------------------------------------------------- | -------
~~`java`~~                                   | *Deprecated*, see `javaVersions` instead.                      | Java 8
`reproducibleBuilds`                         | Whether to configure archive options                           | `true`
`includeJavaSoftwareComponentInPublications` | If the standard java artifacts should be added to publications | `true`
`javaVersions`                               | Options to configure which java versions are targeted and built with (see [`javaVersions`](#javaversions)) | *see below*

## `javaVersions`

This sub-section of the extension exposes specific properties about which Java language versions should be targeted, built with, and tested against. The new toolchains support in Gradle 6.7 is used to enforce specific versions.

- *target*: The specific Java version to target. This setting will apply the `--release` flag where necessary.
- *minimumToolchain*: The minimum toolchain. If `target` is a higher version than this version, `target` will be used as the minimum toolchain version instead.
- *strictVersions*: If true, will enforce that exactly the minimum toolchain version is used, and will run tests on versions other than the current JVM. This defaults to false, unless the `CI` environment variable is set (as it is on GitHub Actions and Travis) or the `strictMultireleaseVersions` Gradle property is set.
- *testWith(versions...)*: Add other Java versions to test with. Each test version must be at least the `target` version.
- *enablePreviewFeatures*: Whether to enable Java preview features for the target version. Default `false`.


## Repository extensions

*Indra* provides a mechanism to declare custom maven repositories in a way compatible with both Groovy and Kotlin buildscripts. Internally it is only used for the `sonatypeSnapshots` repository, but the same mechanism is extensible for use in other plugins.

**Example:**

```kotlin

// Declare some repositories, with extension functions for Kotlin buildscripts

fun RepositoryHandler.myRepo() = myRepo.addTo(this)
private val myRepo = RemoteRepository(
  name = "myRepo", 
  url = "https://my.repository.url/", 
  releases = true /* whether the repo should be searched for release artifacts */, 
  snapshots = false /* whether the repo should be searched for snapshot artifacts */
)

internal val allRepos = listOf(
  myRepo
)

// Then register them with a Project, for use in Groovy build scripts

class InMyPlugin : Plugin<Project> {
  override fun apply(project: Project) {
    // [...]
    registerRepositoryExtensions(repositories, allRepos)
    // [...]
  }
}
```
