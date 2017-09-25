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


## Registr/unregister your addon to TST


## Open new child tab from a specific tab

## Manipulate tree

## Get tree infomation

## Prevent focus changing when the current tab is closed

