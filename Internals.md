- Script are written in JavaScript and executed using Java Rhino.

- Chrome is launched and controlled from the Java process.

- Communication to Chrome is over a WebSocket, a Chrome extension creates the WebSocket
  and connects to the Java process.  From there any JavaScript calls made in the script
  to the Browser object (returned from pizza.open()) are over the WebSocket as RPC calls.
  Our Chrome extension handles these requests.

- The Chrome extension is written in JavaScript. It talks to the Chrome Extension API &
  also the DevTools API to implement its automation features.

- Page load and http timings are recorded using the DevTools API.

We have access to both the [Chrome Extensions API](https://developer.chrome.com/extensions/api_index) and the [DevTools API](https://chromium.googlesource.com/chromium/blink/+/master/Source/devtools/protocol.json).
