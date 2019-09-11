Running standalone Processor
----------------------------

Use Docker image [`atomgraph/processor`](https://hub.docker.com/r/atomgraph/processor/).

Using Processor in your application
------------------------

To add AtomGraph Processor dependency:
* for a stable version
  * find [the latest one on Maven](http://mvnrepository.com/artifact/org.graphity/processor/)
* for a `SNAPSHOT` version
  * [build from source](#building-from-source)
* add GP as a Maven dependency in your project using an IDE, or in the `pom.xml` file:

        <dependencies>
            <dependency>
                <groupId>com.atomgraph</groupId>
                <artifactId>processor</artifactId>
                <version>1.1.3</version>
            </dependency>
        </dependencies>

* add or edit `main/webapp/WEB-INF/web.xml` with [Configuration](Configuration)

Building from source
--------------------

  * [install AtomGraph Core](../../graphity-core/wiki/Installation) dependency
  * checkout the source code
  * build it as `jar` using Maven (`dependency` Maven profile: `mvn -Pdependency package`)
  * build it as `war` using Maven (`standalone` Maven profile: `mvn -Pstandalone package`)

See also [AtomGraph Client installation](../../graphity-client/wiki/Installation).