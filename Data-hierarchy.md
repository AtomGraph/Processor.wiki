Graphity has a built-in document layout convention, which uses RDF classes from the [Graphity Processor vocabulary](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) and membership properties from [SIOC](http://rdfs.org/sioc/spec/):
```
  @base         <https://github.com/Graphity/> .
  @prefix gp:	<http://graphity.org/gp#> .
  @prefix foaf: <http://xmlns.com/foaf/0.1/> .
  @prefix sioc:	<http://rdfs.org/sioc/ns#> .

  <> a foaf:Document, gp:Container, gp:Space, sioc:Container, sioc:Space . # webapp root resource

  <graphity-client> a foaf:Document, gp:Container, sioc:Container ; # 1st level container
    sioc:has_parent <> .

  <graphity-core> a foaf:Document, gp:Container, sioc:Container ; # 1st level container
    sioc:has_parent <> .

  <graphity-processor> a foaf:Document, gp:Container, sioc:Container ; # 1st level container
    sioc:has_parent <> .

  <graphity-processor/wiki> a foaf:Document, gp:Container, sioc:Container ; # 2nd level container
    sioc:has_parent <graphity-processor> .

  <graphity-processor/wiki/Data-hierarchy> a foaf:Document, gp:Item, sioc:Item ; # 2nd level item
    sioc:has_container <graphity-processor/wiki> .

  <graphity-processor/pulse> a foaf:Document, gp:Item, sioc:Item ; # 1st level item
    sioc:has_container <graphity-processor> .
```
And so on, deeper down into the container tree where items are leaves - just like folders and files in a filesystem.

```
<> a gp:Space
+-- <graphity-client> a gp:Container
+-- <graphity-core> a gp:Container
+-- <graphity-processor> a gp:Container
|   +-- <wiki> a gp:Container
|   |   +-- <Data-hierarchy> a gp:Item
|   +-- <pulse> a gp:Item
```
All HTTP-accessible resources (which excludes hash URIs such as `<graphity-processor#this>`) are `foaf:Document`s.
By convention, the slashes in the URI structure mark a SIOC parent/children relation in RDF.