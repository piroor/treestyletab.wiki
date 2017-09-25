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
browser.runtime.onMessageExternal.addListener((aMessage, aSender) => {
  switch (aSender.id) {
    case kTST_ID:
      switch (aMessage.type) {
        ...
        case 'ready':
          registerToTST(); // passive registeration for secondary (or after) startup
          break;
        ...
      }
      break;
  }
});
registerToTST(); // aggressive registeration on initial installation
```

After your addon is successfully registered, it will receive messages from TST via the event listener registered to `browser.runtime.onMessageExternal`.

## Open new child tab from a specific tab

To open new child tab from any existing tab, you just need to specify `openerTabId` option (available at Firefox 57 and later) for `browser.tabs.create()`. For example:

```javascript
var [activeTab, ] = await browser.tabs.query({
  active: true,
  currentWindow: true
});
browser.tabs.create({
  url: 'http://www.example.com/',
  openerTabId: activeTab.id
});
```

## Manipulate tree

```javascript
var success = await browser.runtime.sendMessage(kTST_ID, {
  type: 'collapse-tree',
  tab:  activeTab.id
});
```

```javascript
var success = await browser.runtime.sendMessage(kTST_ID, {
  type: 'expand-tree',
  tab:  activeTab.id
});
```

## Get tree information

```javascript
// Get single tree from single (parent) tab
var tab = await browser.runtime.sendMessage(kTST_ID, {
  type: 'get-tree',
  tab:  activeTab.id
});
// The returned "tab" is an instance of tabs.Tab, but it 
// will have two extra properties: "states" and "children".
```

```javascript
// Get multiple trees from parent tabs
var tabs = await browser.runtime.sendMessage(kTST_ID, {
  type: 'get-tree',
  tabs: [1, 2, 3]
});
// An array of extended tabs.Tab will be returned.
```

```javascript
// Get trees for all tabs in the current window
var tabs = await browser.runtime.sendMessage(kTST_ID, {
  type: 'get-tree',
  tabs: '*'
});
// An array of extended tabs.Tab will be returned.
// Note that same tab can appear in the result as their child.
```

```javascript
// Get trees in the window
var tabs = await browser.runtime.sendMessage(kTST_ID, {
  type:   'get-tree',
  window: window.id
});
// An array of extended tabs.Tab will be returned.
// In this case, only root tabs appear in the list.
// You need to see their `children` to retrieve all tabs in the window.
```

## Prevent focus changing when the current tab is closed

If your addon provides something feature to control focusing of tabs for closed current tab, you can prevent TST's behavior.
In other words, if no one prevents TST's behavior, TST will switch tab focus to something suitable when the current tab is closed.

To cancel TST's default behavior, you need to listen a message `try-move-focus-from-closing-current-tab` and return `true` for it. For example:

```javascript
browser.runtime.onMessageExternal.addListener((aMessage, aSender) => {
  switch (aSender.id) {
    case kTST_ID:
      switch (aMessage.type) {
        ...
        case 'try-move-focus-from-closing-current-tab':
          let focusChanged = ...; // you'll do something here
          return Promise.resolve(focusChanged);
        ...
      }
      break;
  }
});
```