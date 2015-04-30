RDF input
---------
Here's the map of Graphity Processor API:

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Request payload</th>
      <th>Target class</th>
      <th>Operation</th>
      <th>Target graph</th>
      <th>Provenance</th>
      <th>Response status</th>  
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><samp>POST</samp></td>
      <td><code>gp:Container</code></td>
      <td><code>gp:Container</code></td>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td>every <code>foaf:Document</code> gets <code>sioc:has_container &lt;target&gt;</code>
      <td><samp>303 See Other</samp></td>
    </tr>
    <tr>
      <td><samp>POST</samp<</td>
      <td><code>gp:Item</code></td>
      <td><code>gp:Container</code></td>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td>every <code>gp:Container</code> gets <code>sioc:has_parent &lt;target&gt;</code>
      <td><samp>303 See Other</samp></td>
    </tr>
    <tr>
      <td><samp>PUT</samp></td>
      <td><code>gp:Item</code></td>
      <td><code>gp:Item</code></td>
      <td><code>DELETE</code> using <code>gp:update</code> ; <code>INSERT DATA</code></td>
      <td>default</td>
      <td></td>
      <td><samp>200 OK</samp></td>
    </tr>
    <tr>
      <td><samp>PUT</samp></td>
      <td><code>gp:Item</code></td>
      <td>none</td>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td>???</td>
      <td><samp>201 Created</samp></td>
    </tr>
    <tr>
      <td><samp>DELETE</samp></td>
      <td></td>
      <td><code>gp:Container</code>/<code>gp:Item</code></td>
      <td><code>DELETE</code> using <code>gp:update</code></td>
      <td>default</td>
      <td></td>
      <td><samp>204 No Content</samp></td>
    </tr>
  </tbody>
</table>

Validation
----------

Blank `node` skolemization
------------------------