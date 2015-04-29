Graphity has a built-in document layout convention, which uses RDF classes from the [Graphity Processor vocabulary](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) and membership properties from [SIOC](http://rdfs.org/sioc/spec/):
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
And so on, deeper down into the container hierarchy where items are leaves - a parent/child relationship just like with folders and files in a filesystem.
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