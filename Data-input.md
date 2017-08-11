RDF input
---------

`POST` HTTP request to a `dh:Container` is used to create a new child resource, while `PUT` is used to replace existing representation. The update is done using SPARQL Update template attached to resource template using `dh:update` property. However, [Graph Store Protocol]() is often more convenient .

Here's the map of AtomGraph Processor API:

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
      <td><code>dh:Container</code></td>
      <td rowspan="2"><code>dh:Container</code></td>
      <td>every <code>foaf:Document</code> gets <code>sioc:has_container &lt;target&gt;</code>
      <td rowspan="2"><code>INSERT DATA</code></td>
      <td rowspan="2">default</td>
      <td rowspan="2"><samp>303 See Other</samp> if success<br/><samp>400 Bad Request</samp> if constraint validation</td>
    </tr>
    <tr>
      <td><code>dh:Document</code></td>
      <td>every <code>dh:Container</code> gets <code>sioc:has_parent &lt;target&gt;</code>
    </tr>
    <tr>
      <td rowspan="2"><samp>PUT</samp></td>
      <td rowspan="2"><code>dh:Document</code></td>
      <td><code>dh:Document</code></td>
      <td></td>
      <td><code>DELETE</code> using <code>dh:update</code><br/>
        <code>INSERT DATA</code>
      </td>
      <td rowspan="2">default</td>
      <td><samp>200 OK</samp> if success<br/><samp>400 Bad Request</samp> if constraint validation</td>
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
      <td><code>dh:Container</code></td>
      <td rowspan="2"></td>
      <td rowspan="2"><code>DELETE</code> using <code>dh:update</code></td>
      <td rowspan="2">default</td>
      <td rowspan="2"><samp>204 No Content</samp></td>
    </tr>
    <tr>
      <td><code>dh:Document</code></td>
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
@prefix dh:	<http://www.w3.org/ns/ldt/document-hierarchy/domain#> .
@prefix sp:     <http://spinrdf.org/sp#> .
@prefix spin:	<http://spinrdf.org/spin#> .
@prefix dqc:	<http://semwebquality.org/ontologies/dq-constraints#> .

dh:Document a rdfs:Class, owl:Class, dh:Template ;
    spin:constraint [ a dqc:MissingProperties ;
	    sp:arg1 dh:Document ;
	    sp:arg2 dh:slug
	] .
```
and the following `POST` request body:

```
@prefix dh:	<http://www.w3.org/ns/ldt/document-hierarchy/domain#> .

_:item a dh:Document .
```
The request will be rejected, as the `_:item` resource has `dh:Document` type but does not have the `dh:slug` property required by the SPIN constraint.

Blank node skolemization
------------------------

Blank nodes in `POST` request payload are skolemized, i.e. renamed into URI resources. A special URI template value is defined on a resource template using `dh:skolemTemplate`. Variable names in the template map to property local names in the blank node resource description, and property values are bound to the variables during URI building. They may have to be percent-escaped (using `%`) if they contain [reserved characters](https://en.wikipedia.org/wiki/Percent-encoding#Percent-encoding_reserved_characters).

Resources that are do not have `foaf:Document` type (e.g. denoting `foaf:Person` or `skos:Concept` that is the topic of the document) are skolemized using the document URI template, and `#this` fragment identifier is added.
After a relative URI is built from the template, it is resolved against the request URI and becomes absolute.
Only resources with types `rdfs:definedBy` the sitemap ontology are skolemized, unmatched bnodes are left untouched. 

For example, using `http://localhost:8080/Web-Client/items/` as `POST` request URI, skolemizing the following request body
```
@prefix dh:	<http://www.w3.org/ns/ldt/document-hierarchy/domain#> .
@prefix foaf:   <http://xmlns.com/foaf/0.1/> .

_:item a dh:Document ;
  foaf:primaryTopic _:thing .
_:thing a a owl:Thing ;
  rdfs:label "I'm a Thing" ;
  foaf:isPrimaryTopicOf _:item .
```

while processing a sitemap with the following triples
```
dh:Document dh:skolemTemplate "{primaryTopic.label}" . # fake property path, using local names only` 
owl:Thing dh:skolemTemplate "{label}" .
```
yields following result which is ready to be stored in the triplestore:
```
@prefix dh:	<http://www.w3.org/ns/ldt/document-hierarchy/domain#> .
@prefix foaf:   <http://xmlns.com/foaf/0.1/> .

<http://localhost:8080/Web-Client/items/I%27m%20a%20Thing> a dh:Document ;
  foaf:primaryTopic <http://localhost:8080/Web-Client/items/I%27m%20a%20Thing#this> .
<http://localhost:8080/Web-Client/items/I%27m%20a%20Thing#this> a owl:Thing ;
  foaf:isPrimaryTopicOf <http://localhost:8080/Web-Client/items/I%27m%20a%20Thing> .
```