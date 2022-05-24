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