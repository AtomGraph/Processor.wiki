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
  <dt>gp:uriTemplate</dt>
  <dd>URI template for resource matching (JAX-RS syntax)</dd>
  <dt>gp:skolemTemplate</dt>
  <dd>Container-relative URI template for blank node skolemization (JAX-RS syntax)</dd>
  <dt>gp:cacheControl</dt>
  <dd>Value of the HTTP <code>Cache-Control</code> response header</dd>

</dl>

HATEOAS
-------

Classes
=======
