Graphity has a built-in document layout convention, which uses RDF classes from the [Graphity Processor vocabulary](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) and membership properties from [SIOC](http://rdfs.org/sioc/spec/):
```
  @base <https://github.com/Graphity/> .

  <> a gp:Container, gp:Space, sioc:Container, sioc:Space .

  <graphity-client> a gp:Container, sioc:Container ;
    sioc:has_parent <> .

  <graphity-processor> sioc:has_parent <> .
    sioc:has_parent <> .

  <graphity-core> sioc:has_parent <> .

  <graphity-processor/pulse> a gp:Item, sioc:Item ;
    sioc:has_container <graphity-processor/> .


```
And so on, deeper down into the container tree where items are leaves - just like folders and files in a filesystem.

By convention, the slashes in the URI structure mark a SIOC parent/children relation in RDF.