RDF input
---------
Here's the map of Graphity Processor API:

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
      <td><samp>POST</samp></td>
      <td><code>gp:Container</code></td>
      <td><code>gp:Container</code></td>
      <td>every <code>foaf:Document</code> gets <code>sioc:has_container &lt;target&gt;</code>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td><samp>303 See Other</samp></td>
    </tr>
    <tr>
      <td><samp>POST</samp<</td>
      <td><code>gp:Item</code></td>
      <td><code>gp:Container</code></td>
      <td>every <code>gp:Container</code> gets <code>sioc:has_parent &lt;target&gt;</code>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td><samp>303 See Other</samp></td>
    </tr>
    <tr>
      <td><samp>PUT</samp></td>
      <td><code>gp:Item</code></td>
      <td><code>gp:Item</code></td>
      <td></td>
      <td><code>DELETE</code> using <code>gp:update</code><br/>
        <code>INSERT DATA</code>
      </td>
      <td>default</td>
      <td><samp>200 OK</samp></td>
    </tr>
    <tr>
      <td><samp>PUT</samp></td>
      <td><code>gp:Item</code></td>
      <td>none</td>
      <td>???</td>
      <td><code>INSERT DATA</code></td>
      <td>default</td>
      <td><samp>201 Created</samp></td>
    </tr>
    <tr>
      <td rowspan="2"><samp>DELETE</samp></td>
      <td rowspan="2"></td>
      <td><code>gp:Container</code></td>
      <td rowspan="2"></td>
      <td rowspan="2"><code>DELETE</code> using <code>gp:update</code></td>
      <td rowspan="2">default</td>
      <td rowspan="2"><samp>204 No Content</samp></td>
    </tr>
    <tr>
      <td><code>gp:Item</code></td>
    </tr>
  </tbody>
</table>

Validation
----------

Blank node skolemization
------------------------