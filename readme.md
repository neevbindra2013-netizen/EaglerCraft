For your first time setting eaglercraft without search history up, follow these steps.
1. IMPORTANT: visit http://example.com
2. Press command+option+j and paste in this script into the console:```javascript
javascript:(function(){
  var w = window.open('about:blank', '_blank');
  w.document.write(
    '<body style="background:#111;color:#fff;font-family:sans-serif">' +
    '<div id="u">Loading...<br><br>' +
    '<input type="file" id="f" accept=".html"> ' +
    '<button id="r">Reset Saved File</button></div>' +
    '<script>' +
    'var q = indexedDB.open("EC", 1);' +
    'q.onupgradeneeded = e => e.target.result.createObjectStore("s");' +
    'q.onsuccess = e => {' +
      'var d = e.target.result,' +
          'g = d.transaction("s").objectStore("s").get("h");' +
      'g.onsuccess = () => {' +
        'if (g.result && !location.hash) run(g.result);' +
        'else document.getElementById("u").firstChild.textContent = "Select Eaglercraft .html once:";' +
      '};' +
      'document.getElementById("f").onchange = ev => {' +
        'var fr = new FileReader();' +
        'fr.onload = () => {' +
          'd.transaction("s", "readwrite").objectStore("s").put(fr.result, "h");' +
          'run(fr.result);' +
        '};' +
        'fr.readAsText(ev.target.files[0]);' +
      '};' +
      'document.getElementById("r").onclick = () => {' +
        'd.transaction("s", "readwrite").objectStore("s").delete("h");' +
        'location.reload();' +
      '};' +
    '};' +
    'function run(c) { document.open(); document.write(c); document.close(); }' +
    '<\/script></body>'
  );
  w.document.close();
})();
```
3. Click Choose file and choose your 26.3.html file
4. Load Eagler and wait until it prompts you to log in. Then, if on java, use the same username as your java account so the accounts
automatically link. If you are on bedrock, put any username and follow the steps in the Minecraft Server Groupchat to link your eagler
and Bedrock accounts.
5. Click add server, and type in the ip sent in the google doc, making sure you clicked relay as opposed to wisp or eaglerx.
6. Press play and log in with your password.
If you are playing any time after the first, just do steps 1 and 2.
