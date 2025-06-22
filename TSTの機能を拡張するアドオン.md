([English Version](https://github.com/piroor/treestyletab/wiki/Helper-addons-extending-functionality-of-TST))

TSTは[他の拡張機能向けのAPI](https://github.com/piroor/treestyletab/wiki/API-for-other-addons)を提供しています。以下は、TSTのサイドバーパネルの機能を拡張する既知のアドオンの一覧です。

## piro_or（TST作者）によるアドオン

* [Multiple Tab Handler](https://addons.mozilla.org/firefox/addon/multiple-tab-handler/) タブの長押しで、タブの複数選択を開始できるようになります。また、クローズボックスの長押しで複数のタブをまとめて閉じることもできます。
* [TST Active Tab in Collapsed Tree](https://addons.mozilla.org/firefox/addon/tst-active-tab-in-collapsed-tr/) 折りたたんだツリーの親タブについて、[そのツリーの中で最後にアクティブだったタブへの参照を表示します](https://github.com/piroor/treestyletab/issues/2192)。
* [TST Active Tab on Scroll Bar](https://addons.mozilla.org/firefox/addon/tst-active-tab-on-scroll-bar/) スクロールバー上に、アクティブなタブの位置を示すマーカーを表示します。
* [TST Auto Group Tabs](https://addons.mozilla.org/firefox/addon/tst-auto-group-tabs/) 新しく開かれたタブを様々な条件でグループ化します。
* [TST Auto Sticky Tabs](https://addons.mozilla.org/firefox/addon/tst-auto-sticky-tabs/) 特定の状態のタブを自動的にタブバーの端に貼り付けられるようにします。
* [TST Bookmarks Subpanel](https://addons.mozilla.org/firefox/addon/tst-bookmarks-subpanel/) TSTのサイドバーの下側に「ブックマーク」サイドバーパネルの小型版を表示します。
* [TST Indent Line](https://addons.mozilla.org/firefox/addon/tst-indent-line/) Visual Studio Codeのようなインデントの線を表示します。
* [TST Lock Tree Collapsed](https://addons.mozilla.org/firefox/addon/tst-lock-tree-collapsed/) ツリーを折りたたんだ状態に固定できるようにします。（この機能はTST 3.3.0～3.3.6の組み込みの機能でしたが、分離されました）
* [TST More Tree Commands](https://addons.mozilla.org/firefox/addon/tst-more-tree-commands/) TSTのツリーを操作するためのコンテキストメニュー及びキーボードショートカット用コマンドを提供します。
* [TST Open Bookmarks as Partial Tree](https://addons.mozilla.org/firefox/addon/tst-open-bookmarks-as-partial-/) ブックマークフォルダ内の一部の項目のみを部分的なツリーとして開く機能を提供します。また、ブックマークからコンテナーを指定してタブのツリーを開く事もできます。
* [TST Tab Drag Handle](https://addons.mozilla.org/firefox/addon/tst-tab-drag-handle/) タブをブックマークするか別ウィンドウに切り離すかを選んでドラッグ操作を開始するためのつまみをタブの上に表示します。（この機能はTST 2.6.0～3.3.6の組み込みの機能でしたが、分離されました）

## サードーパーティによるヘルパーアドオン

* [Add Last Active Class To Tab](https://addons.mozilla.org/firefox/addon/add-last-active-class-to-tab/) 「1つ前にアクティブだったタブ」に特別なスタイル指定を適用できるようにします。
* [Auto Tab Discard](https://addons.mozilla.org/firefox/addon/auto-tab-discard/) TSTのサイドバー上のコンテキストメニューに対応しています。
* [Bookmark Tree for Tree Style Tab](https://addons.mozilla.org/firefox/addon/bookmark-tree-for-tst/) ツリーをブックマークしたり復元したりできるようにします。（TST3.2.0以降のバージョンでは、似た機能がTSTに含まれています）
* [Move unloaded tabs for Tree Style Tab](https://addons.mozilla.org/firefox/addon/move-unloaded-tabs-for-tst/) 読み込み待機状態のタブを、その状態のままでサイドバー上でドラッグ操作できるようにします。
* [Parent Tab Switcher](https://addons.mozilla.org/firefox/addon/parent-tab-switcher/) 親レベルのタブの間でフォーカスを移動するためのキーボードショートカットを提供します。
* [Tab flip for Tree Style Tab](https://addons.mozilla.org/firefox/addon/tab-flip-for-tree-style-tab/) アクティブなタブをクリックすると、その直前まで見ていたタブにフォーカスを戻すようになります。
* [Tab Search](https://addons.mozilla.org/firefox/addon/tab-search/) タブの検索機能とTSTのサイドバー内のタブの絞り込み機能を提供します。
* [Tab Unloader for Tree Style Tab](https://addons.mozilla.org/firefox/addon/tab-unload-for-tree-style-tab/) サイドバー上のタブのクリック操作でタブをアンロードできるようにします。
* [Toggle Native Tab Bar](https://addons.mozilla.org/firefox/addon/toggle-native-tab-bar/) [専用のuserChrome.cssの指定](https://github.com/irvinm/Toggle-Native-Tab-Bar/blob/main/README.md#required-entering-css-to-hide-or-show-the-native-tab-bar-into-userchromecss)と組み合わせて、水平タブバーの表示・非表示を簡単に切り替えられるようにします。
* [Tree Style Tab Focus Preceding Tab on Close](https://addons.mozilla.org/firefox/addon/tst-focus-preceding-tab/) アクティブなタブを閉じたとき、次のタブではなく前のタブにフォーカスを移動するようにします。
* [Tree Style Tab in Separate Window](https://addons.mozilla.org/firefox/addon/tst-in-separate-window/) TSTのサイドバーを別ウィンドウで表示します。
* [Tree Style Tab Mouse Wheel](https://addons.mozilla.org/firefox/addon/tree-style-tab-mouse-wheel/) ホイールスクロールでアクティブなタブを切り替えられるようにします。
* [TST Active and Total Tabs Counter](https://addons.mozilla.org/firefox/addon/tst-active-and-total-tabs-ctr/) ウィンドウ内および全体のアンロードされていないタブの数を「新しいタブ」ボタンの中に表示します。
* [TST Change Close Tab Button Behavior（TSTのタブを閉じるボタンの挙動を変更）](https://addons.mozilla.org/firefox/addon/tst-change-close-tab-button-be/) ツリーの開閉状態にかかわらず、親タブのクローズボックスのミドルクリックでツリー全体を閉じられるようにします。
* [TST Colored Tabs](https://addons.mozilla.org/firefox/addon/tst-colored-tabs/) タブのドメインに基づいてタブの背景色を変えます。
* [TST Colorize Tabs](https://addons.mozilla.org/firefox/addon/tst-colorize-tabs/) タブを強調するために、個々のタブに色を設定できるようにします。
* [TST Fade Old Tabs](https://addons.mozilla.org/firefox/addon/tst-fade-old-tabs/) タブを「recent（最近）」「older（古い）」「oldest（とても古い）」の3種類に分類し、それぞれに異なる透明度を設定します。
* [TST Folder Expand Collapse](https://addons.mozilla.org/firefox/addon/tst-folder-expand-collapse/) グループ化用のタブをシングルクリックだけで、そのタブにフォーカスを移動せずにツリーを開閉できるようにします。
* [TST Hoverswitch](https://addons.mozilla.org/firefox/addon/tst-hoverswitch/) タブの上にカーソルをかざしてフォーカスを切り替えられるようにします。
* [TST insert as next root sibling](https://addons.mozilla.org/firefox/addon/tst-insert-as-next-sibling/) 新しいタブをツリーの最上位の階層の隣の位置に開くようにします。
* [TST Lock](https://addons.mozilla.org/firefox/addon/tst-lock/) Ctrl-Shift-クリックしたタブをロックし、誤って閉じられないようにします。
* [TST-MiddleClick](https://addons.mozilla.org/firefox/addon/tst-middleclick/) 「閉じたタブを開き直す」「現在アクティブなタブを閉じる」といった操作を、サイドバーの空の領域上でのミドルクリックで実行します。
* [TST New Tabs First](https://addons.mozilla.org/firefox/addon/tst-new-tabs-first/) 子タブでない形で開かれた新しいタブを、サイドバーの最上部に配置するようにします。
* [TST Number Navigation](https://addons.mozilla.org/firefox/addon/tst-number-navigation/) 表示されている（TSTのサイドバー内で折りたたまれていない）タブのみに番号順でフォーカスするためのショートカットを提供します。
* [TST Select Random Tab](https://addons.mozilla.org/firefox/addon/tst-select-random-tab/) ツリー内のタブをランダムに選択するコンテキストメニュー項目を追加します。
* [tst-tabcount](https://addons.mozilla.org/firefox/addon/tst-tabcount/) タブに番号を表示します。
* [TST Tab Favorites](https://addons.mozilla.org/firefox/addon/tst-tab-favorites/) よく訪れるタブをお気に入りに登録し、キーボードショートカットでそれらの間をフォーカス移動できるようにします。
* [TST Tab Search](https://addons.mozilla.org/firefox/addon/tst-search/) サイドバー内のタブをフィルタリングして表示する検索窓を（サブパネルとして）追加します。
* [UnloadTabs](https://addons.mozilla.org/firefox/addon/unload-tabs/) TSTのサイドバー上のコンテキストメニューに対応しています。
* [TST New Tab On Double Click](https://addons.mozilla.org/en-US/firefox/addon/tst-new-tab-on-double-click/) 既存のタブをダブルクリックしたときに新しいタブを開く。