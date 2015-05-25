Graphity has a built-in document layout convention, which uses RDF classes from the [Graphity Processor vocabulary](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) and membership properties from [SIOC](http://rdfs.org/sioc/spec/).

Dataset
-------

In the dataset, a structure of this wiki could be described like this:

```
  @base         <https://github.com/Graphity/> .

  @prefix gp:	<http://graphity.org/gp#> .
  @prefix foaf: <http://xmlns.com/foaf/0.1/> .
  @prefix sioc:	<http://rdfs.org/sioc/ns#> .

  # webapp root resource
  <> a foaf:Document, gp:Container, gp:Space, sioc:Container, sioc:Space .

  # 1st level container
  <graphity-client> a foaf:Document, gp:Container, sioc:Container ;
    sioc:has_parent <> .

  # 1st level container
  <graphity-core> a foaf:Document, gp:Container, sioc:Container ;
    sioc:has_parent <> .

  # 1st level container
  <graphity-processor> a foaf:Document, gp:Container, sioc:Container ;
    sioc:has_parent <> .

  # 2nd level container
  <graphity-processor/wiki> a foaf:Document, gp:Container, sioc:Container ;
    sioc:has_parent <graphity-processor> .

  # 2nd level item
  <graphity-processor/wiki/Data-hierarchy> a foaf:Document, gp:Item, sioc:Item ;
    sioc:has_container <graphity-processor/wiki> .

  # 1st level item
  <graphity-processor/pulse> a foaf:Document, gp:Item, sioc:Item ;
    sioc:has_container <graphity-processor> .
```
And so on, deeper down into the container hierarchy where items are leaves - a parent/child relationship just like with folders and files in a file system.

Abstract concepts and physical things
-------------------------------------

Abstract concepts and things that cannot be directly accessed over HTTP but can still be described in RDF documents can be attached to the document hierarchy using `foaf:isPrimaryTopicOf` and `foaf:primaryTopic` properties:

```
  @base         <https://github.com/Graphity/> .

  @prefix foaf: <http://xmlns.com/foaf/0.1/> .
  @prefix doap: <http://usefulinc.com/ns/doap#> .
  @prefix dct:  <http://purl.org/dc/terms/> .
  @prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

  <> a foaf:Document ;
    foaf:primaryTopic <#project> .

  <#project> a doap:Project ;
    dct:created "2011-09-13"^^xsd:date ;
    foaf:isPrimaryTopicOf <> .

```

Resource tree
-------------

Here the example above is depicted as a resource tree, with resource URIs relative to their parents':

```
<>
+-- <graphity-client>
+-- <graphity-core>
+-- <graphity-processor>
|   +-- <wiki>
|   |   +-- <Data-hierarchy>
|   +-- <pulse>
```
All HTTP-accessible resources (which excludes hash URIs such as `<graphity-processor#this>`) are `foaf:Document`s.
By convention, the slashes in the URI structure mark a SIOC parent/children relation in RDF.

Sitemap
-------

In the sitemap ontology, the template for the parent/child relationships is expressed using `rdfs:subClassOf` and `owl:Restriction`s. Here is an example from the [Graphity Processor vocabulary](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) with hierarchy-related properties only:

```
@base           <http://graphity.org/gp> .

<#Space> a rdfs:Class, owl:Class, <#Template> ;
    rdfs:subClassOf foaf:Document, sioc:Space, sioc:Container, <#Container> ;
     rdfs:label "Space" ;
     rdfs:comment "Application space that all resources belong to (usually also root container)" ;
     rdfs:isDefinedBy <#> .

<#Container> a rdfs:Class, owl:Class, <#Template> ;
    rdfs:subClassOf foaf:Document, sioc:Container ,
        [ a owl:Restriction ;
            owl:onProperty sioc:has_parent ;
            owl:allValuesFrom <#Space>
        ] ;
    rdfs:label "Container" ;
    rdfs:comment "First-level container" ;
    rdfs:isDefinedBy <#> .

<#Item> a rdfs:Class, owl:Class, <#Template> ;
    rdfs:subClassOf foaf:Document, sioc:Item,
        [ a owl:Restriction ;
            owl:onProperty sioc:has_container ;
            owl:allValuesFrom <#Container>
        ] ;
    rdfs:label "Item" ;
    rdfs:comment "Child item of a first-level container" ;
    rdfs:isDefinedBy <#> .
```