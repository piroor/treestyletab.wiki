This describes about Tree Stype Tab 2.x API for other WebExtensions-based addons.
See also [old documentation about Legacy TST 0.19.x](http://piro.sakura.ne.jp/xul/_treestyletab.html.en#api) ([Japanese ttranslation](http://piro.sakura.ne.jp/xul/_treestyletab.html#api))

## Abstract

To communicate with TST, you need to send message to TST via `browser.runtime.sendMessage()`. You need to specify TST's internal ID `treestyletab@piro.sakura.ne.jp` as the first argument of the method, and a message object must be specified as the second argument. For example:

```javascript
const kTST_ID = 'treestyletab@piro.sakura.ne.jp';
var success = await browser.runtime.sendMessage(kTST_ID, {
  type: 'register-self',
  name: 'My Addon'
});
```

You'll receive returned value of the API as a promise.


## Register/unregister your addon to TST

You need to register your addon to TST, to receive notification messages from TST.
The returned promise will be filled with a boolean value `true`, when TST successfully process the message.

```javascript
async function registerToTST() {
  var success = await browser.runtime.sendMessage(kTST_ID, {
    type: 'register-self',
    // The name of your addon (optional)
    name: browser.i18n.getMessage('extensionName'),
    // Extra style rules applied in the sidebar (optional)
    style: `
      .tab.unread {
        color: red;
      }
    `
  });
}
registerToTST();
```

When you addon is loaded and initialized before TST is initialized, no one responds to the message and you'll fail to register your addon.
Because TST cannot broadcast any message to unknown addons, your addon won't redeive any message from TST until it is successfully registered.
So the user need to reload your addon manually if he install TST after your addon.

TST caches IDs of known registered addons and sends a message `ready` to them when TST is successfully initialized.
For secondary and after startup cases, you should listen the message to re-register your addon safely, like:

```javascript
browser.runtime.onMessageExternal((aMessage, aSender) => {
  switch (aSender.id) {
    case kTST_ID:
      switch (aMessage.type) {
        case 'ready':
          registerToTST(); // passive registeration for secondary (or after) startup
          break;
      }
      break;
  }
});
registerToTST(); // aggressive registeration on initial installation
```


## Open new child tab from a specific tab

## Manipulate tree

## Get tree infomation

## Prevent focus changing when the current tab is closed

