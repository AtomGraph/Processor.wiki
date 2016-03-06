Graphity Processor is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) 

JAX-RS application
------------------

Each GP application is also JAX-RS application and must have a configured entry class (either `Application` from Graphity Processor or its subclass):

        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>org.graphity.processor.Application</param-value>
        </init-param>

This part of configuration is required for the [deployment of JAX-RS application subclass on a Servlet container](https://jsr311.java.net/nonav/releases/1.1/spec/spec3.html#x3-160002.3.2).

Data source
-----------

Graphity Processor can either:
* read data from a file (within or outside the webapp). That is configured using `http://graphity.org/gp#dataset`.
* read data from a remote SPARQL service. That is configured using `http://www.w3.org/ns/sparql-service-description#endpoint` and `http://graphity.org/gp#graphStore`. If the service uses HTTP Basic authentication, credentials can be supplied using `http://jena.hpl.hp.com/Service#queryAuthUser` and `http://jena.hpl.hp.com/Service#queryAuthPwd`.

_Do not confuse the dataset with the sitemap._ Sitemap is the blueprint of application structure containing URI and SPARQL templates (<a href="https://en.wikipedia.org/wiki/Tbox">TBox</a>). Dataset or SPARQL endpoint is where the instance data is queried from (<a href="https://en.wikipedia.org/wiki/Abox">ABox</a>). The instance types should be aligned with sitemap classes.

Currently supported parameters
------------------------------

Each parameter is declared as `<init-param>` under `<servlet>`, for example:

        <init-param>
            <param-name>http://graphity.org/gp#dataset</param-name>
            <param-value>/org/graphity/processor/dataset/dataset.trig</param-value>
        </init-param>

_You should always specify a full absolute URI in `<param-name>`._

<dl>
  <dt><samp>http://graphity.org/gp#dataset</samp></dt>
  <dd>Location of the RDF quad file which will be served as the webapp's dataset. Relative to the <a href="../blob/master/src/main/resources/">src/main/resources</a> folder</dd>
  <dt><samp>http://graphity.org/gp#ontology</samp></dt>
  <dd>URI of the principal OWL ontology for this application. Needs to refer to <samp>owl:Ontology</samp> instance, not the ontology file. Can be mapped to a local file using <a href="../blob/master/src/main/resources/location-mapping.n3">location-mapping.n3</a>.</dd>
  <dt><samp>http://graphity.org/gp#sitemapRules</samp></dt>
  <dd>A string with <a href="https://jena.apache.org/documentation/inference/#rules">Jena rules</a>. The rules will be used to add inference to the sitemap model. The default rules are configured for annotation inheritance on resource templates.</dd>
  <dt><samp>http://graphity.org/gp#cacheSitemap</samp></dt>
  <dd>Boolean value indicating whether the sitemap ontology is cached in OntDocumentManager. <code>true</code> by default. Turning caching off is useful when testing or debugging the sitemap.</dd>
  <dt><samp>http://www.w3.org/ns/sparql-service-description#endpoint</samp></dt>
  <dd>SPARQL endpoint the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></samp></dd>
  <dt><samp>http://graphity.org/g#graphStore</samp></dt>
  <dd>Graph Store the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/service">http://localhost:8080/service</a></samp></dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthUser</samp></dt>
  <dd>Username for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthPwd</samp></dt>
  <dd>Password for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://graphity.org/g#preemptiveAuth</samp></dt>
  <dd>If set to <samp>true</samp>, preemptive HTTP Basic authentication for SPARQL endpoint and Graph Store is enabled. In this mode, credentials are included in the request even without challenge</dd>
  <dt><samp>http://graphity.org/g#resultLimit</samp></dt>
  <dd><samp>LIMIT</samp> value Graphity sets on <samp>SELECT</samp> queries executed against the local SPARQL endpoint, in order to limit the number of results</dd>
</dl>

As opposed to [Graphity Core configuration](../../graphity-core/blob/master/src/main/webapp/WEB-INF/web.xml) which specifies <code>Cache-Control</code> response header value for the whole application, the Client allows it to be configured in the sitemap per each [resource template](Templates).

_At some point we might move to native RDF configuration._

See also [Graphity Client configuration](../../graphity-client/wiki/Configuration).