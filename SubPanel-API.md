Tree Style Tab 3.0.18 and later has a new API to embed arbitrary contents into TST's sidebar.


# How to register a subpanel

Your addon can register only one subpanel with the `register-self` message. Here is an example:

```javascript
const TST_ID = 'treestyletab@piro.sakura.ne.jp';

async function registerToTST() {
  try {
    await browser.runtime.sendMessage(TST_ID, {
      type: 'register-self',
      name: browser.i18n.getMessage('extensionName'),
      icons: browser.runtime.getManifest().icons,
      subPanel: {
        title: 'Panel Name',
        url:   `moz-extension://${location.host}/path/to/panel.html`
      }
    });
  }
  catch(_error) {
    // TST is not available
  }
}

browser.runtime.onMessageExternal.addListener((message, sender) => {
  switch (sender.id) {
    case TST_ID:
      switch (message.type) {
        case 'ready': // TST is initialized after your addon.
          registerToTST();
          break;
      }
      break;
  }
});

registerToTST(); // Your addon is initialized after TST.
```

Please note that the sent message has an extra parameter `subPanel`. It should be an object containing two properties `title` and `url`. When the parameter exists, TST automatically loads the URL into an inline frame embedded in TST's sidebar panel.


# How to implement a subpanel

There is a reference implementation of a subpanel: [TST Bookmarks Subpanel](https://github.com/piroor/tst-bookmarks-subpanel). It is a cloned of Firefox's bookmarks sidebar for Tree Style Tab's subpanel.

Subpanel page is loaded into a sandboxed inline frame. You can load any script from the document, but those scripts are executed with quite restricted permissions, in particular [limited WebExtensions API allowed for content scripts](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#WebExtension_APIs) are just available. So basically you'll need to implement things like:

* The background page: Similar to a server process. It will call WebExtensions API based on requests from the frontend, and returns the result.
* The subpanel page: Similar to a frontend webpage. It handles user interactions and send requests to the background page.

## Messaging from a subpanel page to the background page

You simply need to use [`runtime.sendMessage()`](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage). You can receive responses as per usual, like following example:

```javascript
// in a subpanel page
browser.runtime.sendMessage({ type: 'get-bookmarks' }).then(bookmarks => {
  // render contents based on the response
});
browser.runtime.sendMessage({ type: 'get-stored-value', key: 'foo' }).then(data=> {
  // ...
});
```

```javascript
// in the background page
browser.runtime.onMessage.addListener((message, sender) => {
  switch (message.type) {
    case 'get-bookmarks':
      // This API returns a promise, so you just need return it.
      return browser.bookmarks.getTree();

    case 'get-stored-value':
      // If you can construct a response synchronously,
      // you need to wrap it as a promise before returning.
      return Promise.resolve(store[message.key]);
  }
});
```

## Messaging from the background page to a subpanel page

On the other hand, reversed direction messaging is hard a little. You can register listeners for `runtime.onMessage` on a subpanel page, but those listeners won't receive any message. Even if you send messages from the background page with `runtime.sendMessage()`, you'll just see an exception like: `Error: Could not establish connection. Receiving end does not exist.`

Instead, you need to use [`runtime.onConnect`](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onConnect) and [`runtime.sendMessage()`](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API/runtime/connect).

First, you register a listener for `runtime.onConnect` in the background page:

```javascript
// in the background page
const connections = new Set();

browser.runtime.onConnect.addListener(port => {
  // This callback is executed when a new connection is established.
  connections.add(port);
  port.onDisconnect.addListener(() => {
    // This callback is executed when the client script is unloaded.
    connections.delete(port);
  });
});

function broadcastMessage(message) {
  for (const connection of connections) {
    connection.sendMessage(message);
  }
}
```

And, you connect to the background page with `runtime.connect()` from a subpanel page:

```javascript
// in a subpanel page

// connect to the background page
const connection = browser.runtime.connect({
  name: `panel:${Date.now()}` // this ID must be unique
});

connection.onMessage.addListener(message => {
  // handling of broadcasted messages from the background page
  //...
});
```