TST 0.19.x (final version) has a feature to export tree structure information, and TST 2.x can import that. However, [the migration steps are too complicated](https://github.com/piroor/treestyletab/issues/1516#issuecomment-343672522).

Instead, there is another choice [`treestyletab-sesssionstore-migrate`](https://www.npmjs.com/package/treestyletab-sesssionstore-migrate): a utility command to migrate embedded tree structure information in `sessionstore.jsonlz4`.
