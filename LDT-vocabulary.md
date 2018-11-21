**For a standard definition, see [Linked Data Template vocabulary](https://atomgraph.github.io/Linked-Data-Templates/#vocabulary) specification.**

This document summarizes the Linked Data Templates vocabulary in a human-readable form. For RDF version, see the [ldt.ttl](../tree/master/src/main/resources/com/atomgraph/processor/ldt.ttl).

The `ldt:` namespace URI is [`https://www.w3.org/ns/ldt#`](https://www.w3.org/ns/ldt#).

Applications
============

Classes
-------

<dl>
  <dt><code>ldt:Application</code></dt>
  <dd>AtomGraph Processor application</dd>
  <dt><code>ldt:Ontology</code></dt>
  <dd>A class of sitemap ontologies</dd>
</dl>

Properties
----------

<dl>
  <dt><code>ldt:ontology</code></dt>
  <dd>Application ontology</dd>
  <dd>OWL ontology with resource classes (templates)</dd>
  <dt><code>ldt:base</code></dt>
  <dd>Application base URI</dd>
</dl>

Templates
=========

Classes
-------

<dl>
  <dt><code>ldt:Template</code></dt>
  <dd>A class of RDF resources that share the same URI template and SPARQL query template</dd>
  <dt><code>ldt:Parameter</code></dt>
  <dd>A class of RDF resources that represent template parameters, passed as URL query parameter</dd>
  <dd>It should be possible to generalize this for request body parameters as well, but this is currently undefined</dd>
  <dt><code>ldt:Query</code></dt>
  <dd>A union of SPIN's <code>sp:Construct</code> and <code>sp:Describe</code> classes</dd>
  <dd>Could be generalized for ASK and SELECT queries as well</dd>
  <dt><code>ldt:Update</code></dt>
  <dd>A subclass of SPIN's <code>sp:Update</code> class</dd>
</dl>


Properties
----------

These properties can be used on [Linked Data Templates](Linked-Data-Templates#resource-templates):
<dl>
  <dt><code>ldt:extends</code></dt>
  <dd>Inherit LDT properties from the super-template (object-oriented inheritance)</dd>
  <dt><code>ldt:query</code></dt>
  <dd>SPIN query to retrieve resource description (<code>DESCRIBE</code> or <code>CONSTRUCT</code>)</dd>
  <dt><code>ldt:update</code></dt>
  <dd>SPIN update to remove resource description</dd>
  <dt><code>ldt:match</code></dt>
  <dd>URI template for resource matching</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
  <dt><code>ldt:path</code></dt>
  <dd>Container-relative URI template for blank node skolemization</dd>
  <dd>Variable names in the URI template map to property local names in the resource description and can be chained using <code>.</code> as as separator (e.g. <code>{primaryTopic.label}</code>). Property values are bound to the variables during URI building.</dd>
  <dd>See also <a href="http://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp26/index.html">JAX-RS URI template syntax</a>.</dd>
  <dt><code>ldt:fragment</code></dt>
  <dd>URI fragment template, e.g. <code>#this</code>. Uses the same property path syntax as <code>ldt:path</code>.</dd>
  <dt><code>ldt:param</code></dt>
  <dd>Query string parameters as <code>ldt:Parameter</code>s</dd>
  <dt><code>ldt:lang</code></dt>
  <dd><code>rdf:List</code> of BCP47 <a href="https://www.w3.org/TR/rdf11-concepts/#section-Graph-Literal">language tags</a></dd>
  <dt><code>ldt:cacheControl</code></dt>
  <dd>Value of the HTTP <code>Cache-Control</code> response header</dd>
  <dt><code>ldt:loadClass</code></dt>
  <dd>Indicates the Java class that will handle requests matched by this template. Needs to start with <code>java:</code> URI scheme.</dd>
</dl>

Additionally, these properties from the <a href="http://spinrdf.org/spin.html">SPIN vocabulary</a> are supported.

<dl>
  <dt><code>spin:constructor</code></dt>
  <dd><a href="http://spinrdf.org/spin.html#spin-constructors">SPIN constructor</a> query (<code>CONSTRUCT</code>)</dd>
  <dt><code>spin:constraint</code></dt>
  <dd><a href="http://spinrdf.org/spin.html#spin-constraints">SPIN constraint</a> query</dd>
</dl>

HATEOAS
-------

These properties are added by AtomGraph to resource descriptions to enable [HATEOAS](http://en.wikipedia.org/wiki/HATEOAS) state transitions over HTTP:
<dl>
  <dt><code>ldt:arg</code></dt>
  <dd>Connects hypermedia state to a parameter argument</dd>
  <dt><code>ldt:paramName</code></dt>
  <dd>The parameter local name of an argument</dd>
</dl>