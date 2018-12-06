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
    <dd>Maps to <code>DESCRIBE ?this WHERE { ?this ?p ?o }</code> query</dd>
    <dt><code>ct:SPARQLEndpoint</code></dt>
    <dd>SPARQL endpoint template</dd>
    <dd>Matches <code>/sparql</code></dd>
    <dd>Defines <a href="https://www.w3.org/TR/sparql11-protocol/">SPARQL 1.1 Protocol</a> parameters</dd>
    <dt><code>ct:GraphStore</code></dt>
    <dd>Matches <code>/service</code></dd>
    <dd>Defines <a href="https://www.w3.org/TR/sparql11-http-rdf-update/">SPARQL 1.1 Graph Store Protocol</a> parameters</dd>
</dl>

[Named Graphs](../blob/master/src/main/resources/com/atomgraph/processor/ngt.ttl)
---------------------------------------------------------------------------------

<dl>
    <dt><code>ngt:Document</code></dt>
    <dd>Extends <code>ct:Document</code></dd>
    <dd>Maps to <code>DESCRIBE ?this WHERE { GRAPH { ?this ?p ?o } }</code> query</dd>
</dl>

[Document Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/dht.ttl)
---------------------------------------------------------------------------------------

[Topic Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/tht.ttl)
------------------------------------------------------------------------------------