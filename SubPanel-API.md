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