**See the [Linked Data Templates](https://atomgraph.github.io/Linked-Data-Templates/) for a detailed specification of how templates are defined and executed**

Ontologies
-------

AtomGraph sitemap ontology contains Linked Data Templates (LDTs) expressed in RDF/OWL. The ontology is defined like this:

```turtle
: a ldt:Ontology ;
    owl:imports ct:, sp: ;
    owl:versionInfo "1.0.0" ;
    rdfs:label "Example templates" .
```

LDT ontologies can import other ontologies (LDT or not) using `owl:imports`. A common case is importing some of the [built-in ontologies](Built-in-ontologies).

Templates
---------

LDT template matches a class of document resources that:
* their URI identifiers share the same URI pattern (match specified URI template)
* their RDF representation was generated from the same SPARQL query

However it is not a "class" in an OWL sense.

Correspondingly, there are two required properties for a template:
* `ldt:match` value is the [URI template](#uri-templates) matched against HTTP request URI
* `ldt:query` value is the [SPARQL query](#query-templates) executed against the application's SPARQL service (after [query bindings](query-bindings) are applied)

For example:
```turtle
:LabelResources a ldt:Template ;
    ldt:match "/resources/labelled" ;
    ldt:query :DescribeLabelResources ;
    rdfs:isDefinedBy : .
```
The template URI does not matter for the matching process, but it allows template reuse, e.g. [extending](#inheritance) templates or referencing them from another LDT ontology.

`rdfs:isDefinedBy` identifies which LDT ontology the template belongs to. Templates can also have [additional properties](https://github.com/AtomGraph/Processor/wiki/LDT-vocabulary#properties-1).

Inheritance
----------

Templates can extend each other using the `ldt:extends` property. Extending templates inherit LDT annotation properties from super-templates, unless they override inheritance by defining their own property.

We modify our example to extend a built-in template and override its properties:

```turtle
:LabelResources a ldt:Template ;
    ldt:extends ct:Document ;
    ldt:match "/resources/labelled" ;
    ldt:query :DescribeLabelResources ;
    ldt:param :LabelParam ;
    rdfs:label "Labelled resource container" ;
    rdfs:isDefinedBy : .
```

`ct:Document` is the lowest-level [built-in template](Built-in-ontologies#templates). In this example the sub-template overrides all of super-template's properties so the inheritance has no effect.

URI templates
-------------

AtomGraph Processor is using the JAX-RS `@Path` [URI template syntax](http://docs.oracle.com/cd/E19798-01/821-1841/ginpw/index.html), which is based on [Java-style regexp pattern](http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html). JAX-RS defines a priority algorithm which LDT is using to select the best match even if the request URI is matching multiple templates. For example, a more specific `/resources/labelled` takes precedence over the catch-all `/{path: .*}`.

Query templates
--------------

AtomGraph Processor is using TopBraid [SPIN API](http://topbraid.org/spin/api/) to store and manage SPARQL queries as RDF. Queries are instances of [SPIN query](http://spinrdf.org/sp.html#sp-Queries) class, e.g. of `sp:Describe` or `sp:Construct`. For example:

```turtle
:DescribeLabelResources a sp:Describe ;
      sp:text """
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dct:  <http://purl.org/dc/terms/>

DESCRIBE ?this ?resource WHERE {
    {
        SELECT ?resource
        WHERE {
            ?resource rdfs:label|dct:title ?label .
            FILTER isURI(?resource) .
        }
    } .
}""" ;
    rdfs:isDefinedBy : .
```
SPIN also allows using instances of [SPIN Templates](http://spinrdf.org/spin.html#spin-templates) wherever a query is expected (they are known as "template calls").

Read more about [SPIN - SPARQL Inferencing Notation](http://spinrdf.org).

Parameters
----------

Templates can have parameters:

```turtle
:LabelParam a ldt:Parameter ;
    rdfs:label "Label parameter" ;
    spl:predicate :label ;
    spl:optional true ;
    spl:valueType xsd:string ;
    rdfs:isDefinedBy : .
```

Parameters can be optional or mandatory and can define a value type. The local name of the predicate is the name by which it can be referenced in the URL query string, i.e. `label` in this case. A value provided for a parameter is called an argument, e.g. `?label=foo`.

Query bindings
--------------

Like in SPIN API, `?this` variable has a special meaning in AtomGraph. When processing SPARQL query, LDT always sets values to the following variables:
<dl>
  <dt>?this</dt>
  <dd>the absolute URI of the request (<em>excluding query string</em>)</dd>
</dl>

For example, if a template is with a query `DESCRIBE ?this`, what will be executed is `DESCRIBE <http://localhost:8080/>` if request to [http://localhost:8080](http://localhost:8080) matches this template.

Moreover, template parameter arguments become query bindings as well.

Execution
---------

Lets consider our `:LabelResources` template and assume that our LDT server's base URI is `http://localhost:8080/`.

During [request processing](How-Processor-works) in Processor, if the `http://localhost:8080/resources/labelled?label=foo` URI is dereferenced, the following query will be executed on the SPARQL backend:

    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
    PREFIX sioc: <http://rdfs.org/sioc/ns#>
    PREFIX dc:   <http://purl.org/dc/elements/1.1/>
    PREFIX dct:  <http://purl.org/dc/terms/>

    DESCRIBE <http://localhost:8080/resources/labelled> ?resource WHERE {
        {
            SELECT ?resource
            WHERE {
                ?resource rdfs:label|dct:title "foo" .
                FILTER isURI(?resource) .
            }
        } .
    }

As you can see, `?this` has been bound to the request URI, and `?label` has been bound to the argument value `foo`.
Without the argument value present, `?label` would *not* be bound and would remain a variable.

_Note that the base URI of the RDF dataset in the SPARQL service needs to be aligned with the base URI of the Processor instance. Considering the example above, the dataset should contain some `http://localhost:8080/`-based URIs, otherwise `?this` will never match any resources and the query results will be empty, leading to a [`404 Not Found` response](HTTP-API#crud-operations)._

User interface templates
------------------------

For user interface support, see [AtomGraph Web-Client](../../Web-Client/wiki/How-Web-Client-works).