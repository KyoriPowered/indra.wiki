The base plugin applies the following settings:

- Adds a `sonatypeSnapshots()` [repository extension](#repository-extensions) for the Sonatype OSS snapshots repository.
- Enforces `UTF-8` encoding for source code, Javadoc, and resource filtering
- Applies all list options and generate method parameter names in bytecode
- Applies the `release`, `sourceCompatibility`, and `targetCompatibility` options for a chosen Java target (configured in the extension)
- Instructs all `Test` tasks to use the JUnit platform (as used by JUnit 5)
- Generates source and javadoc jars
- Makes builds more reproducible by configuring archive tasks to discard file timestamps and use reproducible file order
- Adds the `java` `SoftwareComponent` to the [[publishing plugin|indra-publishing]]'s managed publication
- Auto-links Javadoc to the target Java release's API documentation
- Adds basic support for producing multi-release jars

## `indra` extension properties

Property                                       | Description                                                    | Default
---------------------------------------------- | -------------------------------------------------------------- | -------
`reproducibleBuilds()`                         | Whether to configure archive options                           | `true`
`includeJavaSoftwareComponentInPublications()` | If the standard java artifacts should be added to publications | `true`
`javaVersions()`                               | Options to configure which java versions are targeted and built with (see [`javaVersions`](#javaversions)) | *see below*

## `javaVersions`

This sub-section of the extension exposes specific properties about which Java language versions should be targeted, built with, and tested against. The new toolchains support in Gradle 6.7 is used to enforce specific versions.

- *target()*: The specific Java version to target. This setting will apply the `--release` flag where necessary.
- *minimumToolchain()*: The minimum toolchain. If `target` is a higher version than this version, `target` will be used as the minimum toolchain version instead.
- *strictVersions()*: If true, will enforce that exactly the minimum toolchain version is used, and will run tests on versions other than the current JVM. This defaults to false, unless the `CI` environment variable is set (as it is on GitHub Actions and Travis) or the `strictMultireleaseVersions` Gradle property is set.
- *testWith(versions...)*: Add other Java versions to test with. Each test version must be at least the `target` version.
- *enablePreviewFeatures()*: Whether to enable Java preview features for the target version. Default `false`.

## Multi-release jar configuration

**New in v2.0.0:** Indra adds the `multirelease` extension to each source set in the project. This allows producing multi-release jars, optionally supporting JPMS modules.

While variants can be added to any source set, Indra has some default integrations for the `main` and `test` source sets. In `main`, any use of multirelease variants will result in any `Test` tasks using the project's output jar rather than unpacked directories, to run tests taking into account multirelease variants. In `test`, any multirelease variant will be added as test classes to the equivalent versioned test task declared in `testWith`. This allows writing tests that target a higher Java version than the overall project is built for.

Be aware that Eclipse does not support per-`SourceSet` Java language target versions, so indra will set the in-IDE language level for the entire project to the highest multi-release variant used.

### Configurable properties

- *alternateVersions*: A series of Java version numbers to target. Each version number must be greater than `8`, *and* greater than the `target` version set in `javaVersions`.
- *moduleName*: The name of a module, optional unless the final artifact is actually a java module.
- *configureVariants*: Register actions that will be executed for every variant created. This allows configuring tasks that may be created for the underlying source set representing the multirelease variant.
- *requireAllPackagesExported*: Register a validation task that will ensure all packages in a module are exported. The overload that takes an Action to configure the task, for such things as configuring exclusions
- *applyToJavadoc*: A flag to reconfigure the Javadoc task for this source set to include content from multirelease variants. This allows producing modular Javadoc from a multi-release artifact.

### Example

This creates a Java 9 multirelease variant, assuming that the project's base version is Java 8. A module name is specified, allowing a `module-info` file to be provided.

```kotlin

sourceSets {
  main {
    multirelease {
      alternateVersions(9)
      moduleName("com.example.myproject")
    }
  }
}

```

## Repository extensions

### Sonatype OSSRH Snapshots

*(since v2.1.0)* Indra registers an extension on a project's repository handler that allows registering the traditional `oss.sonatype.org` snapshot repository, as well as newer `sNN` (ex. `s01`) repository instances with the project.

Gradle 7.4 adds the code generation features necessary for this new syntax to be useful in Kotlin buildscripts, but for Groovy buildscripts it can be used on any version.

The supported methods are:

```groovy
repositories {
  sonatype.ossSnapshots() // on oss.sonatype.org
  sonatype.s01Snapshots() // on s01.oss.sonatype.org
  sonatype.snapshotsOn(host) // any future numbered hosts
}
```

### Custom repositories

*Indra* provides a mechanism to declare custom maven repositories in a way compatible with both Groovy and Kotlin buildscripts. Internally it is only used for the `sonatypeSnapshots` repository, but the same mechanism is extensible for use in other plugins.

Gradle 7.4 introduces DSL stub generation for repository extensions to Kotlin buildscripts, so this functionality is less applicable in newer versions, and will likely not see much further development.

#### Example

```kotlin

// Declare some repositories, with extension functions for Kotlin buildscripts

fun RepositoryHandler.myRepo() = myRepo.addTo(this)
private val myRepo = RemoteRepository.releasesOnly(
  /* name = */ "myRepo", 
  /* url = */ "https://my.repository.url/",
)

internal val allRepos = listOf(
  myRepo
)

// Then register them with a Project, for use in Groovy build scripts

class InMyPlugin : Plugin<Project> {
  override fun apply(project: Project) {
    // [...]
    Repositories.registerRepositoryExtensions(repositories, allRepos)
    // [...]
  }
}
```

## Eclipse annotation processing

If the `com.diffplug.eclipse.apt` plugin is applied to the project that Indra is applied to, Indra will configure it to integrate with Buildship, and ensure that the generated `.factorypath` is an accurate mirror of Gradle's annotation processor list. This is in contrast to the default behaviour, which is to merge the Gradle `annotationProcessor` configuration into the existing file.
