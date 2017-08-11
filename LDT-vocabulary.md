**For a standard definition, see [Linked Data Template vocabulary](https://atomgraph.github.io/Linked-Data-Templates/#vocabulary) specification.**

This document summarizes the AtomGraph Processor vocabularies in a human-readable form. For RDF versions, see the [resources](../tree/master/src/main/resources/com/atomgraph/processor) folder.

The `ldt:` namespace URI is [`https://www.w3.org/ns/ldt#`](https://www.w3.org/ns/ldt#).

Applications
============

Classes
-------

<dl>
  <dt>ldt:Application</dt>
  <dd>AtomGraph Processor application</dd>
  <dt>ldt:Ontology</dt>
  <dd>A class of sitemap ontologies</dd>
</dl>

Properties
----------

<dl>
  <dt>ldt:ontology</dt>
  <dd>Application ontology</dd>
  <dd>OWL ontology with resource classes (templates)</dd>
  <dt>ldt:baseUri</dt>
  <dd>Application base URI</dd>
</dl>

Templates
=========

Classes
-------

<dl>
  <dt>ldt:Template</dt>
  <dd>A class of RDF resources that share the same URI template and SPARQL query template</dd>
</dl>


Properties
----------

These properties can be used on [Linked Data Templates](Linked-Data-Templates#resource-templates):
<dl>
  <dt>ldt:query</dt>
  <dd>SPIN query to retrieve resource description (<code>DESCRIBE</code> or <code>CONSTRUCT</code>)</dd>
  <dt>ldt:update</dt>
  <dd>SPIN update to remove resource description</dd>
  <dt>ldt:path</dt>
  <dd>URI template for resource matching</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
  <dt>ldt:skolemTemplate</dt>
  <dd>Container-relative URI template for blank node skolemization</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
  <dt>ldt:param</dt>
  <dd>Query string parameters as <code>ldt:Argument</code>s</dd>
  <dt>ldt:lang</dt>
  <dd><code>rdf:List</code> of BCP47 <a href="https://www.w3.org/TR/rdf11-concepts/#section-Graph-Literal">language tags</a></dd>
  <dt>ldt:cacheControl</dt>
  <dd>Value of the HTTP <code>Cache-Control</code> response header</dd>
  <dt>ldt:loadClass</dt>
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
  <dt>dh:forClass</dt>
  <dd>Links to constructor resource for the specified class</dd>
  <dt>dh:pageOf</dt>
  <dd>Links page resource to its container resource</dd>
  <dt>dh:limit</dt>
  <dd><code>LIMIT</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>dh:offset</dt>
  <dd><code>OFFSET</code> modifier value for the first <code>SELECT</code> sub-query</dd>
  <dt>dh:orderBy</dt>
  <dd>Variable name of the default <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>dh:desc</dt>
  <dd>If <code>true</code>, sets <code>DESC</code> on <code>ORDER BY</code> for the first <code>SELECT</code> sub-query</dd>
  <dt>dh:slug</dt>
  <dd>A string that will be used to build URI from template such as <code>/{slug}</code></dd>
</dl>

Classes
=======


Built-in Linked Data Templates
==================

<dl>
  <dt>dh:Container</dt>
  <dd>Resource container</dd>
  <dd>Subclass of <code>core:Document</code> and <code>sioc:Container</code></dd>
  <dd>URI template matches request URIs with a trailing slash: <code>{path: .*}/</code></dd>
  <dt>dh:Item</dt>
  <dd>Document resource</dd>
  <dd>Subclass of <code>core:Document</code> and <code>sioc:Item</code></dd>
  <dd>URI template matches all request URIs: <code>{path: .*}</code></dd>
</dl>