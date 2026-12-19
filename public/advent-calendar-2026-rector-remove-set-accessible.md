---
title: ReflectionのsetAccessible()はもう必要ない、Rectorで削除する
tags:
  - PHP
  - rector
private: false
updated_at: '2026-12-19T14:50:32+09:00'
id: 70dcbb2ad424b3856be4
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Reflectionの`ReflectionMethod`クラス、`ReflectionProperty`クラスに定義されている`setAccessible()`メソッドがPHP 8.5で非推奨になりました。

まだ非推奨だからと安心していると、将来のバージョンで`setAccessible()`メソッドが削除されるかもしれません。

そこでRectorを使って削除しましょう。

## 環境

- PHP 8.6.1
- Rector 2.9.4

## なぜ非推奨なのか

PHP 8.1では、Reflectionの利用を簡素化するため、`setAccessible()`を呼び出しても何も起きないようになりました。
この時点では、互換性を維持するために非推奨にはなりませんでした。

https://wiki.php.net/rfc/make-reflection-setaccessible-no-op

PHP 8.5のリリース時点では、`setAccessible()`メソッドが必要だったPHP 8.0はすでにサポートが終了していました。
そのため、PHP 8.5で非推奨になりました。

https://wiki.php.net/rfc/deprecations_php_8_5#deprecate_reflectionsetaccessible

PHP 8.5の非推奨化に関するRFCには、冒頭に次の記載があります。

> The RFC proposes to deprecate the listed functionality in PHP 8.5 and remove it in PHP 9 (except where otherwise noted).

PHP 9で削除される予定です。

## Rectorで削除する

Rectorで削除する場合、**RemoveReflectionSetAccessibleCallsRector**というルールが用意されています。

https://getrector.com/rule-detail/remove-reflection-set-accessible-calls-rector

このルールはPHP 8.1のルールセットに含まれています。
もちろん単独で使えます。

https://github.com/rectorphp/rector-src/commit/6d046c1cc2f3a38d21c6dd1bc160f47291f1a981

次のコードを用意し、**RemoveReflectionSetAccessibleCallsRector**を使って`setAccessible()`を削除します。

```php:A.php
<?php

class A
{
    private int $property;

    private function method(): void
    {
    }
}

$object = new A();

$reflectionProperty = new ReflectionProperty($object, 'property');
$reflectionProperty->setAccessible(true);
$value = $reflectionProperty->getValue($object);

$reflectionMethod = new ReflectionMethod($object, 'method');
$reflectionMethod->setAccessible(false);
$reflectionMethod->invoke($object);
```

rector.phpはドキュメントに書かれている通りです。

```php:rector.php
<?php

use Rector\Config\RectorConfig;
use Rector\Php81\Rector\MethodCall\RemoveReflectionSetAccessibleCallsRector;

return RectorConfig::configure()
    ->withRules([
        RemoveReflectionSetAccessibleCallsRector::class,
    ]);
```

最初は`--dry-run`オプションを付けて実行します。

```sh
./vendor/bin/rector process --dry-run A.php
 1/1 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100%
1 file with changes
===================

1) A.php:12

    ---------- begin diff ----------
@@ Line 12 @@
 $object = new A();

 $reflectionProperty = new ReflectionProperty($object, 'property');
-$reflectionProperty->setAccessible(true);
 $value = $reflectionProperty->getValue($object);

 $reflectionMethod = new ReflectionMethod($object, 'method');
-$reflectionMethod->setAccessible(false);
 $reflectionMethod->invoke($object);
    ----------- end diff -----------

Applied rules:
 * RemoveReflectionSetAccessibleCallsRector


 [OK] 1 file would have been changed (dry-run) by Rector
```

差分で`setAccessible()`の呼び出しが削除対象になっていることを確認できたので、今度は`--dry-run`を外して実行します。

```sh
./vendor/bin/rector process A.php
 1/1 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100%
1 file with changes
===================

1) A.php:12

    ---------- begin diff ----------
@@ Line 12 @@
 $object = new A();

 $reflectionProperty = new ReflectionProperty($object, 'property');
-$reflectionProperty->setAccessible(true);
 $value = $reflectionProperty->getValue($object);

 $reflectionMethod = new ReflectionMethod($object, 'method');
-$reflectionMethod->setAccessible(false);
 $reflectionMethod->invoke($object);
    ----------- end diff -----------

Applied rules:
 * RemoveReflectionSetAccessibleCallsRector


 [OK] 1 file has been changed by Rector
```

はい、`setAccessible()`の呼び出しがきれいに消えましたね。

## まとめ

`setAccessible()`メソッドはPHP 8.1で不要、PHP 8.5で非推奨、そして、PHP 9で削除される予定です。

PHP 8.1以降を利用しているなら、いまのうちにRectorを使って削除しておく方が良さそうですね。
