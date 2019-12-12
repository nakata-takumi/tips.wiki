# GITの設定系とか

プロキシー設定問題
```
git config --global http.proxy http://アドレス:ポート
```

GUIの文字化け問題
```
git config --global gui.encoding utf-8
```

日本語ファイル名の文字化け問題
```
git config --global core.quotepath false
```

ファイル名長すぎ問題
```
git config --global core.longpaths true
```

# gradle系とか

gradle.properties
```
# daemon起動
org.gradle.daemon=true

# JVMメモリを指定
org.gradle.jvmargs=-Xmx2048m -XX:MaxPermSize=512m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8

# パラレルビルド
org.gradle.parallel=true

# 変更があったプロジェクトだけ再ビルド
org.gradle.configureondemand=true
```

build.gradle
```
tasks.withType(JavaCompile) {
    options.incremental = true
}
```

# コード系

## BigDecimal
BigDecimal 比較にequals使うと精度違いによりflaseになるケースあり
```
BigDecimal a = new BigDecimal("1");
BigDecimal b = new BigDecimal("1.0");
if (a.compareTo(b) == 0) {
    System.out.println("一致");
}
```
```
BigDecimal a = new BigDecimal("1");
BigDecimal b = new BigDecimal("1.0");

if (a.equals(b)) {
    System.out.println("精度が違うためこの分岐には入らない");
}
```

指数表記問題
```
NG: decimalValue.toString();
OK: decimalValue.toPlainString();
```