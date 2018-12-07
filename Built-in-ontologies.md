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

[Document Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/dht.ttl)
---------------------------------------------------------------------------------------

<dl>
    <dt><code>dht:Container</code></dt>
    <dd>Extends <code>ct:Document</code></dd>
    <dd>Maps to SPARQL query<pre><code>PREFIX  foaf: &lt;http://xmlns.com/foaf/0.1/&gt;
DESCRIBE ?this ?child
WHERE
  { ?this ?p ?o
    OPTIONAL
      { { SELECT DISTINCT ?child
          WHERE
            {   { ?child sioc:has_parent ?this }
              UNION
                { ?child sioc:has_container ?this }
            }
        }
      }
  }</code></pre></dd>
   <dd><strong>A template needs (directly or indirectly) extend <code>dht:Container</code> and contain a sub-<code>SELECT</code> in its query in order to support pagination.</strong></dd>
</dl>

[Topic Hierarchy](../blob/master/src/main/resources/com/atomgraph/processor/tht.ttl)
------------------------------------------------------------------------------------