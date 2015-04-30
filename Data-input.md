RDF input
---------
Here's the map of Graphity Processor API:

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Request payload</th>
      <th>Target class</th>
      <th>Provenance</th>
      <th>SPARQL operation</th>
      <th>Target graph</th>
      <th>Response status</th>  
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"><samp>POST</samp></td>
      <td><code>gp:Container</code></td>
      <td rowspan="2"><code>gp:Container</code></td>
      <td>every <code>foaf:Document</code> gets <code>sioc:has_container &lt;target&gt;</code>
      <td rowspan="2"><code>INSERT DATA</code></td>
      <td rowspan="2">default</td>
      <td rowspan="2"><samp>303 See Other</samp></td>
    </tr>
    <tr>
      <td><code>gp:Item</code></td>
      <td>every <code>gp:Container</code> gets <code>sioc:has_parent &lt;target&gt;</code>
    </tr>
    <tr>
      <td rowspan="2"><samp>PUT</samp></td>
      <td rowspan="2"><code>gp:Item</code></td>
      <td><code>gp:Item</code></td>
      <td></td>
      <td><code>DELETE</code> using <code>gp:update</code><br/>
        <code>INSERT DATA</code>
      </td>
      <td rowspan="2">default</td>
      <td><samp>200 OK</samp></td>
    </tr>
    <tr>
      <td>none</td>
      <td>???</td>
      <td><code>INSERT DATA</code></td>
      <td><samp>201 Created</samp></td>
    </tr>
    <tr>
      <td rowspan="2"><samp>DELETE</samp></td>
      <td rowspan="2"></td>
      <td><code>gp:Container</code></td>
      <td rowspan="2"></td>
      <td rowspan="2"><code>DELETE</code> using <code>gp:update</code></td>
      <td rowspan="2">default</td>
      <td rowspan="2"><samp>204 No Content</samp></td>
    </tr>
    <tr>
      <td><code>gp:Item</code></td>
    </tr>
  </tbody>
</table>

All RDF serializations supported by Jena (registered in [`RDFLanguages`](https://jena.apache.org/documentation/javadoc/arq/org/apache/jena/riot/RDFLanguages.html)) are accepted.

Validation
----------

All incoming RDF is validated using SPIN API against the `spin:constraint`s in the sitemap. [The validation is executed where???]. If any constraint is violated, the request is rejected and response with `400 Bad Request` status is returned.

The constraints themselves are either `ASK` (for a simple true/false answer) or `CONSTRUCT` (for a more detailed violation message) queries. [The Data Quality Constraints Library](http://semwebquality.org/ontologies/dq-constraints) is a useful ontology to import, as it contains some often needed constraints such as a check for missing properties.

Consider the following resource class with a constraint (other properties omitted):

```
@prefix rdfs:	<http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl:	<http://www.w3.org/2002/07/owl#> .
@prefix gp:     <http://graphity.org/gp#> .
@prefix sp:     <http://spinrdf.org/sp#> .
@prefix spin:	<http://spinrdf.org/spin#> .
@prefix dqc:	<http://semwebquality.org/ontologies/dq-constraints#> .

gp:Item a rdfs:Class, owl:Class, gp:Template ;
    spin:constraint [ a dqc:MissingProperties ;
	    sp:arg1 gp:Item ;
	    sp:arg2 gp:slug
	] .
```
and the following `POST` or `PUT` request body:

```
@prefix gp:     <http://graphity.org/gp#> .

_:item a gp:Item .
```
The request will be rejected, as the `_:item` resource has `gp:Item` type but does not have the `gp:slug` property required by the SPIN constraint.

Blank node skolemization
------------------------