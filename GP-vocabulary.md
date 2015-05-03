This document summarizes the Graphity Processor vocabulary in a human-readable form. For the RDF version, see [gp.ttl](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) (the GP namespace is not dereferancable yet).

The `gp:` namespace IRI is `http://graphity.org/gp#`.

Properties
==========

System
------

Some are used in [Configuration](Configuration), some in Graphity Client XSLT?

<dl>
  <dt>gp:sitemap</dt>
  <dd>Application sitemap</dd>
  <dd>OWL ontology with resource classes (templates)</dd>
  <dt>gp:baseUri</dt>
  <dd>Base URI of the application</dd>
  <dt>gp:absolutePath</dt>
  <dd>Absolute path of the request URI</dd>
  <dt>gp:requestUri</dt>
  <dd>Request URI</dd>
</dl>

Class annotation
----------------

These properties can be used on [resource template](Templates#resource-templates) classes:
<dl>
  <dt>gp:query</dt>
  <dd>SPIN query to retrieve resource description (<code>DESCRIBE</code> or <code>CONSTRUCT</code>)</dd>
  <dt>gp:update</dt>
  <dd>SPIN update to remove resource description</dd>
  <dt>gp:template</dt>
  <dd>SPIN query to construct instance template (<code>CONSTRUCT</code>)</dd>
  <dd>See also <a href="http://spinrdf.org/spin.html#spin-constructors">SPIN Constructors</a>.
  <dt>gp:uriTemplate</dt>
  <dd>URI template for resource matching (JAX-RS syntax)</dd>
  <dt>gp:skolemTemplate</dt>
  <dd>Container-relative URI template for blank node skolemization</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
  <dt>gp:defaultLimit</dt>
  <dd>Default <code>LIMIT</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultOffset</dt>
  <dd>Default <code>OFFSET</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultOrderBy</dt>
  <dd>Default variable name of the default <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultDesc</dt>
  <dd>Default value of <code>DESC</code> on <code>ORDER BY</code> for the first <code>SELECT</code> sub-query. <code>true</code> means <code>DESC</code> is set.</dd>
  <dt>gp:lang</dt>
  <dd>Content language as <code>rdf:langString</code></dd>
  <dt>gp:cacheControl</dt>
  <dd>Value of the HTTP <code>Cache-Control</code> response header</dd>
  <dt>gp:loadClass</dt>
  <dd>Indicates the Java class that will handle requests matched by this template. Needs to start with <code>java:</code> URI scheme.</dd>
</dl>

HATEOAS
-------

These properties are added by Graphity to resource descriptions to enable [HATEOAS](http://en.wikipedia.org/wiki/HATEOAS) state transitions over HTTP:
<dl>
  <dt>gp:pageOf</dt>
  <dd>Links page resource to its container resource</dd>
  <dt>gp:constructorOf</dt>
  <dd>Constructor resource that includes result of the <code>gp:template</code> <code>CONSTRUCT</code> query</dd>
  <dt>gp:mode</dt>
  <dd>Processor mode (e.g. <code>gp:ConstructMode</code>)</dd>
  <dt>gp:limit</dt>
  <dd><code>LIMIT</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultOffset</dt>
  <dd><code>LIMIT</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultOrderBy</dt>
  <dd>Variable name of the default <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:defaultDesc</dt>
  <dd>If <code>true</code>, sets <code>DESC</code> on <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:lang</dt>
  <dd>If `true`, sets `DESC` on `ORDER BY` for the first `SELECT` sub-query</dd>
  <dt>gp:cacheControl</dt>
  <dd>Value of the HTTP <code>Cache-Control</code> response header</dd>
  <dt>gp:loadClass</dt>
  <dd>Indicates the Java class that will handle requests matched by this template. Needs to start with 'java:' URI scheme.</dd>
</dl>

Classes
=======