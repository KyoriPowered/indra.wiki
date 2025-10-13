This plugin applies the the [gradle nexus publish plugin](https://github.com/gradle-nexus/publish-plugin), and adds the Sonatype Central repository to the publishing repositories list.

**New in 2.0.0**, this plugin only applies the publishing plugin if the standard `indra` plugin is applied. This allows it to be applied to the root project (as required by the nexus plugin) when the root project does not itself need to be published.

This plugin **can only be applied on the root project** and will add the OSSRH publication to all subprojects. This is a limitation of the underlying Nexus plugin used. If this is not desired, the OSSRH publishing URLS must be added manually using the normal mechanisms, without this plugin. Using normal publishing URLs will allow publishing just fine, but could result in multiple staging repositories, and prevents closing and releasing the staging repository as part of CI.

Version 3.2.0 adds support for the legacy endpoint of the new Sonatype Central publishing system. This provides a compatibility shim until native Gradle plugins for the new publishing API are more established.