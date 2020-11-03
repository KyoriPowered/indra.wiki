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
`java`                                       | The default `JavaVersion` to target                            | Java 8
`reproducibleBuilds`                         | Whether to configure archive options                           | `true`
`includeJavaSoftwareComponentInPublications` | If the standard java artifacts should be added to publications | `true`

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
