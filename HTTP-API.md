CRUD operations
---------------

This table shows a mapping between URIs, HTTP methods and operations.

| Template | [`GET`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-7.3.1) | [`POST`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-7.3.3) | [`PUT`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-7.3.4) | [`DELETE`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-7.3.5) |
|---|---|---|---|---|
| `dht:Container` | List | Create |   |   |
| `dht:Item` | Read |   | Update | Delete |

The update is done using SPARQL 1.1 Update command defined by the LDT template's [`ldt:update`](LDT-vocabulary) property. However, [Graph Store Protocol](https://www.w3.org/TR/sparql11-http-rdf-update/) is often more convenient .

Content negotiation is implemented via the [`Accept`](https://tools.ietf.org/html/rfc7231#section-5.3.2) request header.
All RDF serializations supported by Jena (registered in [`RDFLanguages`](https://jena.apache.org/documentation/javadoc/arq/org/apache/jena/riot/RDFLanguages.html)) are accepted, plus [RDF/POST](http://www.lsrn.org/semweb/rdfpost.html).

Status codes
-----------

| Method | Success | Failure | Message |
|---|---|---|---|
| `GET` | [`200 OK`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.3.1) | | Resource description returned |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Unrecognized parameter name |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Invalid parameter value |
| | | [`404 Not Found`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.5) | Resource not found |
| | | [`406 Not Acceptable`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.7) | Media type not supported |
| `POST` | [`201 Created`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.3.2) | | Resource created |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Invalid request body syntax |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Constraint violation |
| | | [`404 Not Found`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.5) | Resource not found |
| | | [`409 Conflict`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.10) | Resource already exists |
| | | [`415 Unsupported Media Type`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.16) | Media type not supported |
| `PUT` | [`200 OK`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.3.1) | | Resource description updated |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Invalid request body syntax |
| | | [`400 Bad Request`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.1) | Constraint violation |
| | | [`404 Not Found`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.5) | Resource not found |
| | | [`409 Conflict`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.10) | Resource description has changed |
| | | [`415 Unsupported Media Type`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.16) | Media type not supported |
| `DELETE` | [`204 No Content`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.3.5) | | Resource deleted |
| | | [`404 Not Found`](https://tools.ietf.org/html/draft-ietf-httpbis-semantics-03#section-9.5.5) | Resource not found |

Validation
----------

All incoming RDF is validated using SPIN API against the `spin:constraint`s in the sitemap. If any constraint is violated, the request is rejected and response with `400 Bad Request` status is returned.

The constraints themselves are either `ASK` (for a simple true/false answer) or `CONSTRUCT` (for a more detailed violation message) queries. [The Data Quality Constraints Library](http://semwebquality.org/ontologies/dq-constraints) is a useful ontology to import, as it contains some often needed constraints such as a check for missing properties.

Consider the following resource class with a constraint (other properties omitted):

```
@prefix owl:	<http://www.w3.org/2002/07/owl#> .
@prefix sp:     <http://spinrdf.org/sp#> .
@prefix spin:	<http://spinrdf.org/spin#> .
@prefix dqc:	<http://semwebquality.org/ontologies/dq-constraints#> .

dh:Document a owl:Class ;
    spin:constraint [ a dqc:MissingProperties ;
	    sp:arg1 dh:Document ;
	    sp:arg2 dh:slug
	] .
```
and the following `POST` request body:

```
@prefix dh:	<https://www.w3.org/ns/ldt/document-hierarchy/domain#> .

_:item a dh:Document .
```
The request will be rejected, as the `_:item` resource has `dh:Document` type but does not have the `dh:slug` property required by the SPIN constraint.

Skolemization
-------------

Blank nodes in `POST` request payload are skolemized, i.e. renamed into URI resources. URI template is defined for a class using [`ldt:path`](https://github.com/AtomGraph/Processor/wiki/LDT-vocabulary/_edit#properties-1), which allows to use resource property values in the URI and navigating to related resource descriptions using a property path-like syntax.

Resources that are do not have `foaf:Document` type (e.g. denoting physical object such as `foaf:Person` instance or abstract concept such as `skos:Concept` terms) _should_ have have different URIs from the documents that are describing them. One simple convention for doing that is to use fragment URIs for them, e.g. by adding `#this` fragment to the document URI. Another LDT property [`ldt:fragment`](LDT-vocabulary#properties-1) can be used to specify that for a class.

After a relative URI is built from the template, it is resolved against the request URI and becomes absolute.
Only resources with recognized type classes are skolemized, unmatched bnodes are left untouched. 

For example, using `http://localhost:8080/Web-Client/items/` as `POST` request URI, skolemizing the following request body
```
@prefix dh:	<https://www.w3.org/ns/ldt/document-hierarchy/domain#> .
@prefix foaf:   <http://xmlns.com/foaf/0.1/> .

_:item a dh:Document ;
  foaf:primaryTopic _:thing .
_:thing a a owl:Thing ;
  rdfs:label "I'm a Thing" ;
  foaf:isPrimaryTopicOf _:item .
```

while processing a LDT ontology with the following triples
```
dh:Document ldt:path "{primaryTopic.label}" . # fake property path, using local names only` 
owl:Thing ldt:path "{label}" .
```
yields following result which is ready to be stored in the triplestore:
```
@prefix dh:	<https://www.w3.org/ns/ldt/document-hierarchy/domain#> .
@prefix foaf:   <http://xmlns.com/foaf/0.1/> .

<http://localhost:8080/Web-Client/items/I%27m%20a%20Thing> a dh:Document ;
  foaf:primaryTopic <http://localhost:8080/Web-Client/items/I%27m%20a%20Thing#this> .
<http://localhost:8080/Web-Client/items/I%27m%20a%20Thing#this> a owl:Thing ;
  foaf:isPrimaryTopicOf <http://localhost:8080/Web-Client/items/I%27m%20a%20Thing> .
```