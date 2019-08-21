<h1>PouchDB - Web Storage</h1>


<h2>Servidor apagado</h2>

<table>
  <tr>
    <th>URL</th>
    <th>Method</th>
    <th>Response</th>
    <th>Server</th>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
</table>

<h2>Sin información</h2>

<table>
  <tr>
    <th>URL</th>
    <th>Method</th>
    <th>Response</th>
    <th>Server Status</th>
    <th>Request Payload</th>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/</td>
    <td>GET</td>
    <td>Not found</td>
    <td>404 Not Found</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/</td>
    <td>PUT</td>
    <td>ok: true</td>
    <td>201 Created</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/</td>
    <td>PUT</td>
    <td>{"express-pouchdb":"Welcome!","version":"4.1.0","pouchdb-adapters":["leveldb"],"vendor":{"name":"PouchDB authors","version":"4.1.0"},"uuid":"9c1e41fb-fbc8-48b3-829a-417083a03b8d"}</td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=0&limit=100</td>
    <td>OPTIONS</td>
    <td>This request has no response data available</td>
    <td>204 No Content</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=0&limit=100</td>
    <td>GET</td>
    <td>{"results":[],"last_seq":0}</td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_local/4gHvPtGVZoKzcSFkeBXgRA%3D%3D?</td>
    <td>OPTIONS</td>
    <td>This request has no response data available</td>
    <td>204 No Content</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_local/4gHvPtGVZoKzcSFkeBXgRA%3D%3D?</td>
    <td>GET</td>
    <td>{"error":"not_found","reason":"missing"}</td>
    <td>404 Not Found</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_local/4gHvPtGVZoKzcSFkeBXgRA%3D%3D</td>
    <td>OPTIONS</td>
    <td>This request has no response data available</td>
    <td>204 No Content</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_local/4gHvPtGVZoKzcSFkeBXgRA%3D%3D</td>
    <td>PUT</td>
  <td>{"ok":true,"id":"_local/4gHvPtGVZoKzcSFkeBXgRA==","rev":"0-1"}
</td>
    <td>201 Created</td>
    <td>{"session_id":"d67b8588-4144-4929-a918-4c41323add9b","_id":"_local/4gHvPtGVZoKzcSFkeBXgRA==","history":[{"last_seq":0,"session_id":"d67b8588-4144-4929-a918-4c41323add9b"}],"replicator":"pouchdb","version":1,"last_seq":0}</td>
  </tr>
</table>

<h2>Con información</h2>

<table>
  <tr>
    <th>URL</th>
    <th>Method</th>
    <th>Response</th>
    <th>Server</th>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/</td>
    <td>OPTIONS</td>
    <td>This request has no response data available</td>
    <td>204 No Content</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/</td>
    <td>GET</td><td>{"doc_count":5,"update_seq":5,"backend_adapter":"LevelDOWN","db_name":"not_a_todo_list","auto_compaction":false,"adapter":"leveldb","disk_size":2808,"instance_start_time":"1566421519552"}</td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/</td>
    <td>GET</td>
    <td>{"express-pouchdb":"Welcome!","version":"4.1.0","pouchdb-adapters":["leveldb"],"vendor":{"name":"PouchDB authors","version":"4.1.0"},"uuid":"52a836b5-f0f6-4f89-911c-82d774b1b57b"}</td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=0&limit=100</td>
    <td>OPTIONS</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=0&limit=100</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=5&limit=100</td>
    <td>OPTIONS</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_all_docs?conflicts=true&include_docs=true</td>
    <td>OPTIONS</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list/_changes?style=all_docs&since=5&limit=100</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td><tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  <tr>
    <td>http://127.0.0.1:3005/db/not_a_todo_list</td>
    <td>GET</td>
    <td>Failed to load response data</td>
    <td>down</td>
  </tr>
  </tr>
  
</table>