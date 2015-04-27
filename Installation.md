Running standalone Processor
-------------------------

To run Graphity Processor:
* checkout the source code from this Git repository
* build as a [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html) (as specified by the default `standalone` Maven profile)
* run the webapp in an IDE or deploy the `.war` on a servlet container such as Tomcat
* open the webapp in a browser (on an address such as [http://localhost:8080/](http://localhost:8080/); depends on host, Tomcat port and application context path)

Using Processor in your [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html)
------------------------

To add Graphity Processor dependency:
* add GP as a Maven dependency in your project using an IDE, or in the `pom.xml` file:

        <dependencies>
            <dependency>
                <groupId>org.graphity</groupId>
                <artifactId>processor</artifactId>
                <version>1.1.2</version>
            </dependency>
        </dependencies>

* add `main/webapp/WEB-INF/web.xml` with [Configuration](Configuration)

See also [Graphity Client installation](../../graphity-client/wiki/Installation).