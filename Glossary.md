<dl>
  <dt>sitemap</dt>
  <dd>OWL ontology containing <a href="Linked-Data-Templates">resource templates</a> (<code>ldt:Template</code> instances) which combine URI and SPIN templates and other annotations. There is one principal ontology which can import others using <code>owl:imports</code>. When Linked Data is requested, AtomGraph Processor interprets the sitemap and responds by querying data from/writing data into the dataset via a SPARQL service.</dd>
  <dt>dataset</dt>
  <dd>A file containing instance data (ABox) of the application. Instance types should be aligned with sitemap types and <a href="Document-hierarchy">document hierarchy</a>.</dd>
  <dt>service</dt>
  <dd>A service containing instance data (ABox) of the application and implementing SPARQL 1.1 Protocol and optionally Graph Store Protocol. Instance types should be aligned with sitemap types.</dd>
  <dt>constraint</dt>
  <dd>SPIN constraints are part of the sitemap attached to classes. They validate all write requests with RDF data payload by validating RDF instances against constraints of their type classes, if there are any. If the data is valid, processing continues to skolemization. Otherwise, <samp>400 Bad Request</samp> with violations details is returned.</dd>
  <dt>skolemization</dt>
  <dd>The process of building URIs for blank nodes during <a href="Data-input">data input</a> using URI skolemization templates of <a href="Linked-Data-Templates">resource templates</a>.</dd>
  <dt>topic</dt>
  <dd>The topic of the document. Can be another document but also a physical thing or abstract concept that cannot be directly accesssed over HTTP. They usually have hash URIs, for example ending with <code>#this</code>, or redirect to document URIs. Topic/document relationship is expressed using <code>foaf:isPrimaryTopicOf</code>/<code>foaf:primaryTopic</code> relationships.</dd>
</dl>