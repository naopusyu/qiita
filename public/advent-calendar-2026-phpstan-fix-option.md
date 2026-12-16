---
title: PHPStanの--fixオプションを試してみた
tags:
  - PHP
  - PHPStan
private: false
updated_at: '2026-12-16T07:08:14+09:00'
id: 42c420272c50119a4eed
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHPStan 2.3.5から、検出したエラーを自動修正する`--fix`オプションが追加されました。

https://phpstan.org/user-guide/command-line-usage#--fix%2C---fix-ignored

今回は、このオプションを使ってどのような自動修正が行われるのか試してみます。

## --fixオプションとは

`--fix`オプションを指定すると、PHPStanが検出したエラーのうち、自動修正に対応しているものを修正できます。

```sh
vendor/bin/phpstan analyse --fix
```

## 環境

- PHP 8.6.0
- PHPStan 2.4.0

## 自動修正を試してみる

今回は3つのパターンを試してみます。

- 名前付き引数の修正（argument.named）
- `#[Override]`の追加（method.missingOverride）
- Baselineの不要なエントリーの削除（ignore.unmatched）

また、phpstan.neonは以下の通りです。

```neon:phpstan.neon
parameters:
    level: 10
    paths:
        - src
    checkMissingOverrideMethodAttribute: true
```

### 名前付き引数の修正（argument.named）

`@no-named-arguments`を指定することで、名前付き引数を使用した関数の呼び出しをPHPStanが検出できます。

https://phpstan.org/error-identifiers/argument.named

```php:src/NamedArgument.php
<?php

declare(strict_types=1);

/**
 * @no-named-arguments
 */
function greet(string $name): string
{
    return 'Hello, ' . $name;
}

echo greet(name: 'PHP');
```

上記のサンプルコードに対して、`--fix`オプションを付けて実行します。

```sh
vendor/bin/phpstan analyse src/NamedArgument.php --fix
```

実行後の差分は次のとおりです。

```diff
-echo greet(name: 'PHP');
+echo greet('PHP');
```

名前付き引数が位置引数に置き換わりました。

### `#[Override]`の追加（method.missingOverride）

`checkMissingOverrideMethodAttribute`を有効にすることで、
親クラスのメソッドをオーバーライドしているにもかかわらず、`#[Override]`が付いていないメソッドを検出できます。

https://phpstan.org/error-identifiers/method.missingOverride

```php:src/OverrideMethod.php
<?php

declare(strict_types=1);

class Animal
{
    public function speak(): string
    {
        return '...';
    }
}

class Dog extends Animal
{
    public function speak(): string
    {
        return 'Bow!';
    }
}
```

上記のサンプルコードに対して、`--fix`オプションを付けて実行します。

```sh
vendor/bin/phpstan analyse src/OverrideMethod.php --fix
```

実行後の差分は次のとおりです。

```diff
 class Dog extends Animal
 {
+    #[Override]
     public function speak(): string
     {
         return 'Bow!';
```

`Dog::speak()`に`#[Override]`が追加されました。

### Baselineの不要なエントリーの削除（ignore.unmatched）

PHPのコード修正だけでなく、Baselineの不要なエントリーも自動修正の対象になります。

https://phpstan.org/error-identifiers/ignore.unmatched?utm_source=chatgpt.com

まずは、PHPStanがエラーを検出するコードを用意し、検出されたエラーをBaselineに登録します。

```php:src/Baseline.php
<?php

declare(strict_types=1);

function getName(): string
{
    return 123;
}
```

```sh
vendor/bin/phpstan analyse src/Baseline.php --generate-baseline=phpstan-baseline.neon
```

実行後に作成されたphpstan-baseline.neonがこちらです。

```neon:phpstan-baseline.neon
parameters:
        ignoreErrors:
                -
                        message: '#^Function getName\(\) should return string but returns int\.$#'
                        identifier: return.type
                        count: 1
                        path: src/Baseline.php
```

この生成されたBaselineをphpstan.neonで読み込むように設定します。

```diff
+ includes:
+     - phpstan-baseline.neon

 parameters:
     level: 10
     paths:
         - src
     checkMissingOverrideMethodAttribute: true
```

さきほどのサンプルコードを修正し、エラーが解消した状態で`--fix`オプションを付けて実行します。

```diff
 function getName(): string
 {
-    return 123;
+    return 'PHP';
 }
```

```sh
vendor/bin/phpstan analyse --fix
```

実行後の差分は次のとおりです。

```diff
 parameters:
-       ignoreErrors:
-               -
-                       message: '#^Function getName\(\) should return string but returns int\.$#'
-                       identifier: return.type
-                       count: 1
-                       path: src/Baseline.php
+       ignoreErrors: []
```

Baselineから不要なエントリーが削除されました。

## まとめ

今回はPHPStanの`--fix`オプションを使って、3つのパターンの自動修正を試してみました。

特に、Baselineの不要なエントリーを自動で削除できるのは便利だと感じました。

ほかにも自動修正ができるパターンはあります。
対応しているエラーについては、公式ドキュメントを参照してください。

https://phpstan.org/error-identifiers
