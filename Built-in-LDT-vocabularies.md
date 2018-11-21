Built-in Linked Data Templates
==================

Document Hierarchy Templates
----------------------------

<dl>
  <dt>dht:Container</dt>
  <dd>Resource container</dd>
  <dd>Extends <code>ct:Document</code></dd>
  <dd>URI template matches request URIs with a trailing slash: <code>{path: .*}/</code></dd>
  <dt>dht:Item</dt>
  <dd>Document resource</dd>
  <dd>Subclass of <code>ct:Document</code></dd>
  <dd>URI template matches all request URIs: <code>{path: .*}</code></dd>
</dl>