TST 0.19.x (final version) has a feature to export tree structure information, and TST 2.x can import that. However, [the migration steps are too complicated](https://github.com/piroor/treestyletab/issues/1516#issuecomment-343672522).

Instead, there is another choice [`treestyletab-sessionstore-migrate`](https://www.npmjs.com/package/treestyletab-sessionstore-migrate): a utility command to migrate embedded tree structure information in `sessionstore.jsonlz4`.

## On Windows

### Easiest way with WSL

If you are using Windows 10 Fall Creators Update or later and WSL (Windows Subsystem for Linux) is already activated, descriptions for Linux is available for you. The profile directory is accessible like `/mnt/c/Users/(username)/AppData/Roaming/Mozilla/Firefox/Profiles/xxxxx.default`. For more details, see the next section.

### Native way

*Contribution required: please write genuine steps to install the package on Windows!!*

Install following required software:

 * [Node.js 8.6.0 or later](http://nodejs.org/).
 * [Python 2.7.x (Not 3.x!!)](https://www.python.org/downloads/), and add to `c:\Python27` to the environment variable `PATH`.
 * [Visual Studio Express](https://www.visualstudio.com/vs/visual-studio-express/)

Then start "Node.js command prompt" and install `treestyletab-sessionstore-migrate` globally.

```
C:\Users\(username)> npm install -g treestyletab-sessionstore-migrate
```

Now you are ready to migrate. Go to the profile directory. You can see the path to the profile directory via `about:support`. Then, run the `treestyletab-sessionstore-migrate` command like:

```bash
$ cd %AppData%\Mozilla\Firefox\Profiles\xxxxx.default
$ rename sessionstore.jsonlz4 sessionstore.jsonlz4.bak
$ treestyletab-sessionstore-migrate sessionstore.jsonlz4.bak sessionstore.jsonlz4
```

## On Linux

Install Node.js 8.6.0 or later at first. If you are using old Node.js, [n Nodde version manager](https://github.com/tj/n) will help you to install newer versions of Node.js. Of source you need to install `npm` also.

Then install the `treestyletab-sessionstore-migrate` package globally:

```bash
$ sudo npm install -g treestyletab-sessionstore-migrate
```

Now you are ready to migrate. Go to the profile directory. You can see the path to the profile directory via `about:support`. Then, run the `treestyletab-sessionstore-migrate` command like:

```bash
$ cd ~/.mozilla/firefox/xxxxx.default/
$ mv sessionstore.jsonlz4 sessionstore.jsonlz4.bak # backup for safety! 
$ treestyletab-sessionstore-migrate sessionstore.jsonlz4.bak sessionstore.jsonlz4
```