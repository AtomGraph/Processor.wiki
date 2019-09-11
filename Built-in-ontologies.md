Domain
======
* [Core](../blob/master/src/main/resources/com/atomgraph/processor/c.ttl)
* [Document Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/dh.ttl)

Templates
=========

[Core](../blob/master/src/main/resources/com/atomgraph/processor/ct.ttl)
------------------------------------------------------------------------

<dl>
    <dt><code>ct:Document</code></dt>
    <dd>The most generic LDT template for Linked Data resources</dd>
    <dd>Matches all URIs</dd>
    <dd>Maps to SPARQL query <pre><code>DESCRIBE ?this
WHERE {
    ?this ?p ?o
}</code></pre></dd>
    <dt><code>ct:SPARQLEndpoint</code></dt>
    <dd>SPARQL endpoint template</dd>
    <dd>Matches <code>/sparql</code></dd>
    <dd>Defines all SPARQL 1.1 Protocol parameters</dd>
    <dt><code>ct:GraphStore</code></dt>
    <dd>Matches <code>/service</code></dd>
    <dd>Defines all SPARQL 1.1 Graph Store Protocol parameters</dd>
</dl>

[Named Graphs](../blob/master/src/main/resources/com/atomgraph/processor/ngt.ttl)
---------------------------------------------------------------------------------

<dl>
    <dt><code>ngt:Document</code></dt>
    <dd>Extends <code>ct:Document</code></dd>
    <dd>Maps to SPARQL query <pre><code>DESCRIBE ?this
WHERE
  { GRAPH ?g
      { ?this  ?p  ?o }
  }</code></pre></dd>
</dl>

[Topic Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/tht.ttl)
------------------------------------------------------------------------------------