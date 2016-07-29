Running standalone Processor
----------------------------

To run AtomGraph Processor:
* [build from source](#building-from-source) as a [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html)
* run the webapp in an IDE or deploy the `.war` on a servlet container such as Tomcat
* open the webapp in a browser (on an address such as [http://localhost:8080/graphity-processor](http://localhost:8080/graphity-processor); it depends on host, Tomcat port and application context path)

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
                <groupId>org.graphity</groupId>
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