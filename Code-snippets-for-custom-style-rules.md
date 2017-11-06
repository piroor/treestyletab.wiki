# Table of Contents

See also: [ToC Generator Script](https://gist.githubusercontent.com/piroor/14e42c7eeb876ab71e3202dabcd0ee9e/raw/12082e0a426596e73e64ac7ab7e95024b8b46efd/toc.js)

* [For version 2.x](#for-version-2x)
  * [Show scrollbar in the tab bar rightside #1362](#show-scrollbar-in-the-tab-bar-rightside-1362)
  * [Change styling of pending (unloaded) tabs #1363](#change-styling-of-pending-unloaded-tabs-1363)
  * [Show title of unread tabs in italic](#show-title-of-unread-tabs-in-italic)
  * [Put "new tab" button at the top of the tab bar #1376](#put-new-tab-button-at-the-top-of-the-tab-bar-1376)
  * [Always show the "new tab" button at the bottom edge of the tab bar #1376](#always-show-the-new-tab-button-at-the-bottom-edge-of-the-tab-bar-1376)
  * [Always show the "new tab" button at next to the last tab #1376](#always-show-the-new-tab-button-at-next-to-the-last-tab-1376)
  * [Change tab height #236](#change-tab-height-236)
  * [Put closebox right side, even if I choose "Right side" style #1387](#put-closebox-right-side-even-if-i-choose-right-side-style-1387)
  * [Only show tab close button on hover #1448](#only-show-tab-close-button-on-hover-1448)
  * [Hide scrollbar #1507](#hide-scrollbar-1507)
* [For userChrome.css](#for-userchromecss)
  * [Hide horizontal tabs at the top of the window #1349](#hide-horizontal-tabs-at-the-top-of-the-window-1349)
    * [Show title of current tab at the top of the window instead](#show-title-of-current-tab-at-the-top-of-the-window-instead)
  * [Hide the "Tree Style Tab" header at the top of the sidebar](#hide-the-tree-style-tab-header-at-the-top-of-the-sidebar)
    * [For only Tree Style Tab sidebar #1397](#for-only-tree-style-tab-sidebar-1397)
    * [For all sidebars #1373](#for-all-sidebars-1373)
  * [Reduce minimum width of the sidebar #1373](#reduce-minimum-width-of-the-sidebar-1373)
  * [Move sidebar to right side of browser](#move-sidebar-to-right-side-of-browser)


# For version 2.x

## Show scrollbar in the tab bar rightside [#1362](https://github.com/piroor/treestyletab/issues/1362)

```css
:root.left #tabbar {
  direction: ltr;
}
```

## Change styling of pending (unloaded) tabs [#1363](https://github.com/piroor/treestyletab/issues/1363)

```css
.tab.discarded {
  opacity: 0.75;
}
```

## Show title of unread tabs in italic
```css
.tab.unread .label {
  font-style: italic;
}
```

## Put "new tab" button at the top of the tab bar [#1376](https://github.com/piroor/treestyletab/issues/1376)

```css
#all-tabs { order: 1000; }
```

or

```css
.newtab-button-box {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 20px;
}
#tabbar {
  top: 20px !important;
}
.tab.pinned {
  margin-top: 20px;
}
```

## Always show the "new tab" button at the bottom edge of the tab bar [#1376](https://github.com/piroor/treestyletab/issues/1376)

```css
#tabbar:not(.overflow) .after-tabs {
  display: none;
}
#tabbar:not(.overflow) ~ .after-tabs {
  display: block;
}
```

## Always show the "new tab" button at next to the last tab [#1376](https://github.com/piroor/treestyletab/issues/1376)

```css
#tabbar.overflow .after-tabs {
  display: block;
}
#tabbar.overflow ~ .after-tabs {
  display: none;
}
```

## Change tab height [#236](https://github.com/piroor/treestyletab/issues/236)

```css
:root {
  --tab-height: 20px !important;
}
.tab {
  height: var(--tab-height) !important;
}
```

## Put closebox right side, even if I choose "Right side" style [#1387](https://github.com/piroor/treestyletab/issues/1387)

```css
:root.right .tab .twisty {
  order: -1;
}
:root.right .tab .closebox {
  order: 10000;
}
```

## Only show tab close button on hover [#1448](https://github.com/piroor/treestyletab/issues/1448)

```css
.tab:not(:hover) .closebox {
  display: none;
}
```

## Hide scrollbar [#1507](https://github.com/piroor/treestyletab/issues/1507)

```css
#tabbar { 
  overflow-y: scroll;
}

:root.left #tabbar,
#tabContextMenu,
#tabContextMenu ul {
  margin-left: -15px;
}

:root.right #tabbar {
  margin-right: -15px;
}
```

# For [userChrome.css](http://kb.mozillazine.org/index.php?title=UserChrome.css)

## Hide horizontal tabs at the top of the window [#1349](https://github.com/piroor/treestyletab/issues/1349)

```css
#TabsToolbar > * {
  visibility: collapse;
}
```

### Show title of current tab at the top of the window instead

In about:config, set ``browser.tabs.drawInTitlebar`` to ``true``.

or: hamburger menu -> Customize, check "Title Bar" at the bottom.

## Hide the "Tree Style Tab" header at the top of the sidebar

### For only Tree Style Tab sidebar [#1397](https://github.com/piroor/treestyletab/issues/1397)

```css
#sidebar-box[sidebarcommand="treestyletab_piro_sakura_ne_jp-sidebar-action"] #sidebar-header {
  display: none;
}
```

### For all sidebars [#1373](https://github.com/piroor/treestyletab/issues/1373)

```css
#sidebar-header {
  display: none;
}
```

## Reduce minimum width of the sidebar [#1373](https://github.com/piroor/treestyletab/issues/1373)

```css
#sidebar {
  min-width: 100px !important;
}
```

## Move sidebar to right side of browser

```css
#browser {
-moz-box-direction: reverse !important;
}
```