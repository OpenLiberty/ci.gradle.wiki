## Debugging from Eclipse

Try the Groovy Development Tools (GDT) feature:  https://marketplace.eclipse.org/content/groovy-development-tools

**NOTE:** I had trouble installing into Eclipse 2022-12, but it worked fine installing GDT Version: 4.8.0.v202212311458-e2209-RELEASE
into Eclipse for Java 2022-09.

## Debugging dev mode

In general Gradle debug is done by running with `gradle -Dorg.gradle.debug=true` which launches a daemon in suspended mode, waiting for a debugger attachment (or, if an unused daemon exists it connects to it) on port 5005.

Dev mode is special because it launches a child Gradle build which would potentially need a daemon on the same port, which could be a problem which we're working through now: https://github.com/OpenLiberty/ci.gradle/issues/801

