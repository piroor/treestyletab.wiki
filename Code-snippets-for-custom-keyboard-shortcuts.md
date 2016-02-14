Firefox already have [very large number of keyboard shortcuts](https://support.mozilla.org/kb/keyboard-shortcuts-perform-firefox-tasks-quickly), and other addons also provide their own keyboard shortcuts, I cannot find out safe combinations for my features. So I gave up and decided to provide only [APIs for other addons](http://piro.sakura.ne.jp/xul/_treestyletab.html.en#api). Please use generic addons to customize keyboard shortcuts which can define custom actions based on scripts. Sorry.

See also:

 * [Wiki page collecting keyboard shortcuts · Issue #669](https://github.com/piroor/treestyletab/issues/669 "Wiki page collecting keyboard shortcuts · Issue #669 · piroor/treestyletab")
 * [Toggle hotkey · Issue #156](https://github.com/piroor/treestyletab/issues/156 "Toggle hotkey · Issue #156 · piroor/treestyletab")
 * [Feature Request: Close Group Shortcut · Issue #274](https://github.com/piroor/treestyletab/issues/274 "Feature Request: Close Group Shortcut · Issue #274 · piroor/treestyletab")
 * [Keyboard Shortcuts for modifying tree · Issue #772](https://github.com/piroor/treestyletab/issues/772 "Keyboard Shortcuts for modifying tree · Issue #772 · piroor/treestyletab")
 * [Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836](https://github.com/piroor/treestyletab/issues/836 "Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836 · piroor/treestyletab")


## Toggle show/hide the tab bar

```javascript
if (gBrowser.treeStyleTab.tabbarShown) {
  gBrowser.treeStyleTab.hideTabbar();
} else {
  gBrowser.treeStyleTab.showTabbar();
}
```

## Close the current and all descendant tabs

```javascript
gBrowser.treeStyleTab.removeTabSubtree(gBrowser.selectedTab);
```