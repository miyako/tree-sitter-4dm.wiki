# 新しいMacを使い始めたら

アプリをダウンロードするのではなく[コマンドラインからインストール](https://formulae.brew.sh/cask/atom)しましょう。

```sh
brew install --cask atom
```

そうでないと`apm`ができません。

`1.60.0`の時点でIntelアプリでした。

## Rosetta Terminalが必要？

```xml
<key>LSArchitecturePriority</key>
<array>
    <!-- architecture order of execution for universal binary 2 -->
    <string>x86_64</string>
    <string>arm64</string>
</array>
```

```sh
xattr -rc ./Terminal.app
```

* InfoPlist.strings

```
/* Bundle display name */
"CFBundleDisplayName" = "ターミナル (Intel)";
/* Localized versions of Info.plist keys */
"CFBundleName" = "ターミナル (Intel)";
```

# しかし・・・

nodeがApple Siliconだからでしょうか

```
npm ERR! path /Users/miyako/Documents/GitHub/tree-sitter-4dm/node_modules/tree-sitter-cli
npm ERR! command failed
npm ERR! command sh -c node install.js
npm ERR! /Users/miyako/Documents/GitHub/tree-sitter-4dm/node_modules/tree-sitter-cli/install.js:24
npm ERR!   throw new Error(`Cannot install tree-sitter-cli for architecture ${process.arch}`);
npm ERR!   ^
npm ERR! 
npm ERR! Error: Cannot install tree-sitter-cli for architecture arm64
npm ERR!     at Object.<anonymous> (/Users/miyako/Documents/GitHub/tree-sitter-4dm/node_modules/tree-sitter-cli/install.js:24:9)
npm ERR!     at Module._compile (node:internal/modules/cjs/loader:1097:14)
npm ERR!     at Object.Module._extensions..js (node:internal/modules/cjs/loader:1149:10)
npm ERR!     at Module.load (node:internal/modules/cjs/loader:975:32)
npm ERR!     at Function.Module._load (node:internal/modules/cjs/loader:822:12)
npm ERR!     at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:81:12)
npm ERR!     at node:internal/main/run_main_module:17:47
npm ERR! 
npm ERR! Node.js v17.2.0

npm ERR! A complete log of this run can be found in:
npm ERR!     /Users/miyako/.npm/_logs/2022-05-24T10_26_15_077Z-debug-0.log
```