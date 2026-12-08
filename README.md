# EaglerCraft
How to play eaglercraft w/o search history
For your first time setting up Eaglercraft without search history, follow these steps:

1. **IMPORTANT:** Visit `http://example.com` *(make sure it starts with `http://`, not `https://`)*
2. Press `Cmd + Option + J` (Mac) or `Ctrl + Shift + J` (Windows/Chromebook) to open the Console, and paste in this script, then type in allow pasting and paste it again:

```javascript
(function(){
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

3. Click **Choose File** and choose your `26.3.html` file.
4. Load Eagler and wait until it prompts you to log in. Then, if on Java, use the same username as your Java account so the accounts automatically link. If you are on Bedrock, put any username and follow the steps in the Minecraft Server Groupchat to link your Eagler and Bedrock accounts.
5. Click **Add Server**, and type in the IP sent in the Google Doc, making sure you clicked **Relay** as opposed to Wisp or EaglerX.
6. Press **Play** and log in with your password.

> **Note:** If you are playing any time after the first, just do **steps 1 and 2**.
