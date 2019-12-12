# GITの設定系とか

プロキシー設定問題
```
git config --global http.proxy http://アドレス:ポート
```

日本語ファイル名の文字化け問題
```
git config --global core.quotepath false
```

ファイル名長すぎ問題
```
git config --global core.longpaths true
```