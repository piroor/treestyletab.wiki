Tree Style Tab 3.0.18 and later has a new API to embed arbitrary contents into TST's sidebar.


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

There is a reference implementation of a subpanel: [TST Bookmarks Subpanel](https://github.com/piroor/tst-bookmarks-subpanel). It is a cloned of Firefox's bookmarks sidebar for Tree Style Tab's subpanel.