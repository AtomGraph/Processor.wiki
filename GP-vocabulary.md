This document summarizes the AtomGraph Processor vocabulary in a human-readable form. For the RDF version, see [gp.ttl](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) (the GP namespace is not dereferancable yet).

The temporary `gp:` namespace URI is `http://graphity.org/gp#`.
The final LDT namespace URI will be [`https://www.w3.org/ns/ldt#`](https://www.w3.org/ns/ldt#).

Properties
==========

System
------

Some are used in [Configuration](Configuration), some in AtomGraph Client XSLT?

<dl>
  <dt>gp:ontology</dt>
  <dd>Application ontology</dd>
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

These properties can be used on [Linked Data Templates](Linked-Data-Templates#resource-templates):
<dl>
  <dt>gp:query</dt>
  <dd>SPIN query to retrieve resource description (<code>DESCRIBE</code> or <code>CONSTRUCT</code>)</dd>
  <dt>gp:update</dt>
  <dd>SPIN update to remove resource description</dd>
  <dt>gp:uriTemplate</dt>
  <dd>URI template for resource matching</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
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

Additionally, these properties from the <a href="http://spinrdf.org/spin.html">SPIN vocabulary</a> are supported.

<dl>
  <dt>spin:constructor</dt>
  <dd><a href="http://spinrdf.org/spin.html#spin-constructors">SPIN constructor</a> query (<code>CONSTRUCT</code>)</dd>
  <dt>spin:constraint</dt>
  <dd><a href="http://spinrdf.org/spin.html#spin-constraints">SPIN constraint</a> query</dd>
</dl>

HATEOAS
-------

These properties are added by AtomGraph to resource descriptions to enable [HATEOAS](http://en.wikipedia.org/wiki/HATEOAS) state transitions over HTTP:
<dl>
  <dt>gp:forClass</dt>
  <dd>Links to constructor resource for the specified class</dd>
  <dt>gp:pageOf</dt>
  <dd>Links page resource to its container resource</dd>
  <dt>gp:constructorOf</dt>
  <dd>Links constructor resource to its container</dd>
  <dt>gp:limit</dt>
  <dd><code>LIMIT</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:offset</dt>
  <dd><code>OFFSET</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:orderBy</dt>
  <dd>Variable name of the default <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:desc</dt>
  <dd>If <code>true</code>, sets <code>DESC</code> on <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>gp:slug</dt>
  <dd>A string that will be used to build URI from template such as <code>/{slug}</code></dd>
</dl>

Classes
=======

<dl>
  <dt>gp:Application</dt>
  <dd>AtomGraph Processor application</dd>
  <dt>gp:Ontology</dt>
  <dd>A class of sitemap ontologies</dd>
  <dt>gp:Template</dt>
  <dd>A class of RDF resources that share the same URI template and SPARQL query template</dd>
  <dt>gp:Page</dt>
  <dd>A class of RDF resources that are container pages</dd>
  <dt>gp:Constructor</dt>
  <dd>A class of RDF resources that are container/item constructors</dd>
</dl>

Built-in Linked Data Templates
==================

<dl>
  <dt>gp:Container</dt>
  <dd>Resource container</dd>
  <dd>Subclass of <code>gp:Document</code> and <code>sioc:Container</code></dd>
  <dd>URI template matches request URIs with a trailing slash: `{path: .*}/`</dd>
  <dt>gp:Document</dt>
  <dd>Document resource</dd>
  <dd>Subclass of <code>foaf:Document</code></dd>
  <dd>URI template matches all request URIs: `{path: .*}`</dd>
</dl>