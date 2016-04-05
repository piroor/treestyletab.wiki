Firefox already have [very large number of keyboard shortcuts](https://support.mozilla.org/kb/keyboard-shortcuts-perform-firefox-tasks-quickly), and other addons also provide their own keyboard shortcuts, I cannot find out safe combinations for my features. So I gave up and decided to provide only [APIs for other addons](http://piro.sakura.ne.jp/xul/_treestyletab.html.en#api). Please use other addons (for example: [Dorando keyconfig](https://addons.mozilla.org/en-US/firefox/addon/dorando-keyconfig/)) to customize keyboard shortcuts which can define custom actions based on scripts. Sorry.

See also:

 * [Wiki page collecting keyboard shortcuts · Issue #669](https://github.com/piroor/treestyletab/issues/669 "Wiki page collecting keyboard shortcuts · Issue #669 · piroor/treestyletab")
 * [Toggle hotkey · Issue #156](https://github.com/piroor/treestyletab/issues/156 "Toggle hotkey · Issue #156 · piroor/treestyletab")
 * [Feature Request: Close Group Shortcut · Issue #274](https://github.com/piroor/treestyletab/issues/274 "Feature Request: Close Group Shortcut · Issue #274 · piroor/treestyletab")
 * [Keyboard Shortcuts for modifying tree · Issue #772](https://github.com/piroor/treestyletab/issues/772 "Keyboard Shortcuts for modifying tree · Issue #772 · piroor/treestyletab")
 * [Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836](https://github.com/piroor/treestyletab/issues/836 "Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836 · piroor/treestyletab")
 * [caicui's Vimperator plugin to operate tabs with TST](https://gist.github.com/caisui/1245345)

## Move focus of tabs

Firefox has its own keyboard shortcuts to move focus between tabs, but they are deactivated by default. You need to activate it by userChrome.css like:

```css
.tabbrowser-tab {
  -moz-user-focus: normal !important;
}
```

By the way, `Ctrl-PageUp` and `Ctrl-PageDown` are available to focus previous/next tab by default.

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

## Reload ancestor tabs

```javascript
TreeStyleTabService.getAncestorTabs(gBrowser.selectedTab).forEach(function(aTab) {
  gBrowser.reloadTab(aTab);
});
```

### Jump to the previous tree

```javascript
var root = TreeStyleTabService.getRootTab(gBrowser.selectedTab);
var prev = TreeStyleTabService.getPreviousSiblingTab(root);
if (prev)
  gBrowser.selectedTab = prev;
```

### Jump to the next tree

```javascript
var root = TreeStyleTabService.getRootTab(gBrowser.selectedTab);
var next = TreeStyleTabService.getNextSiblingTab(root);
if (next)
  gBrowser.selectedTab = next;
```

### Open New Tab

#### ...as Child Tab

```javascript
TreeStyleTabService.readyToOpenChildTab(gBrowser.selectedTab);
openUILinkIn(BROWSER_NEW_TAB_URL, "tab");
```

#### ...as Sibling Tab

```javascript
var parent = TreeStyleTabService.getParentTab(gBrowser.selectedTab);
if (parent)
	TreeStyleTabService.readyToOpenChildTab(parent);
openUILinkIn(BROWSER_NEW_TAB_URL, "tab");
```

### Move tab

#### Right

```javascript
gBrowser.treeStyleTab.demoteCurrentTab();
```

#### Left

```javascript
gBrowser.treeStyleTab.promoteCurrentTab();
```

#### Down

```javascript
var tab = gBrowser.selectedTab, b = gBrowser.treeStyleTab.getTabBrowserFromChild(tab).treeStyleTab, next = b.getNextVisibleTab(tab);
if (next) {
    var getTabLevel = (tab) => b.getAncestorTabs(tab).length;
    var nextLevel = getTabLevel(next), tabLevel = getTabLevel(tab);
    if (nextLevel >= tabLevel) {
        if (nextLevel > tabLevel)
            next = b.getNextSiblingTab(tab);
        if (next) {
            while (b.hasChildTabs(next))
                next = b.getLastChildTab(next);
            gBrowser.moveTabTo(tab, next._tPos);
        }
    }
}
```

#### Up

```javascript
var tab = gBrowser.selectedTab, b = gBrowser.treeStyleTab.getTabBrowserFromChild(tab).treeStyleTab, prev = b.getPreviousVisibleTab(tab);
if (prev) {
	var getTabLevel = (tab) => b.getAncestorTabs(tab).length;
	var prevLevel = getTabLevel(prev), tabLevel = getTabLevel(tab);
	if (prevLevel >= tabLevel) {
		if (prevLevel > tabLevel)
			prev = b.getPreviousSiblingTab(tab);
		gBrowser.moveTabTo(tab, prev._tPos);
		var newLevel = getTabLevel(tab);
		while (newLevel-- > tabLevel)
			b.promoteTab(tab);
	}
}
```