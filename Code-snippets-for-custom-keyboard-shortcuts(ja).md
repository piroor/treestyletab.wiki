Firefoxはこれまで[非常にたくさんのキーボードショートカット](https://support.mozilla.org/kb/keyboard-shortcuts-perform-firefox-tasks-quickly)を作成し、他のアドオンもまた自分自身のキーボードショートカットを提供しています。

私は他のアドオンと重複しないショートカットを見つけるのが難しいため、[他のアドオンのためにAPIを提供する](http://piro.sakura.ne.jp/xul/_treestyletab.html.en#api)ことに決めました。他のスクリプトを使って動きを定義することのできるアドオン(例えば[Dorando keyconfig](https://addons.mozilla.org/en-US/firefox/addon/dorando-keyconfig/)など)を使い、キーボードショートカットをカスタマイズしてください。すいません。

関連項目:

 * [Wiki page collecting keyboard shortcuts · Issue #669](https://github.com/piroor/treestyletab/issues/669 "Wiki page collecting keyboard shortcuts · Issue #669 · piroor/treestyletab")
 * [Toggle hotkey · Issue #156](https://github.com/piroor/treestyletab/issues/156 "Toggle hotkey · Issue #156 · piroor/treestyletab")
 * [Feature Request: Close Group Shortcut · Issue #274](https://github.com/piroor/treestyletab/issues/274 "Feature Request: Close Group Shortcut · Issue #274 · piroor/treestyletab")
 * [Keyboard Shortcuts for modifying tree · Issue #772](https://github.com/piroor/treestyletab/issues/772 "Keyboard Shortcuts for modifying tree · Issue #772 · piroor/treestyletab")
 * [Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836](https://github.com/piroor/treestyletab/issues/836 "Supporting PageUp, PageDown, Home, End keys in the tab list · Issue #836 · piroor/treestyletab")
 * [caicui's Vimperator plugin to operate tabs with TST](https://gist.github.com/caisui/1245345)

## tabにフォーカスを移動する

Firefoxはフォーカスをタブ間で移動させるための自分自身のショートカットを持っていますが、デフォルトでは無効化されています。そのため下記userChrome.cssを使い有効化する必要があります。(訳注:このcssを有効にするとtabキーによって選択することができます。)

```css
.tabbrowser-tab {
  -moz-user-focus: normal !important;
}
```

ちなみに、前のタブや後ろのタブを選ぶ `Ctrl-PageUp` や `Ctrl-PageDown` というショートカットがデフォルトで使用可能です。

## Toggle show/hide the tab bar

```javascript
if (gBrowser.treeStyleTab.tabbarShown) {
  gBrowser.treeStyleTab.hideTabbar();
} else {
  gBrowser.treeStyleTab.showTabbar();
}
```

## 現在のタブとその下のタブをすべて閉じる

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

### 新しいタブを開く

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

### tabの移動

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