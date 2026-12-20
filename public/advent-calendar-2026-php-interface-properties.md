---
title: PHPのインターフェイスにプロパティを定義できることを知った
tags:
  - PHP
private: false
updated_at: '2026-12-20T07:07:29+09:00'
id: 534177ae0359a79a243b
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHP 8.3以前は、インターフェイスで名前を取得できることを求めるには、`getName()`のようなメソッドを宣言する必要がありました。

```php
interface UserInterface
{
    public function getName(): string;
}
```

PHP 8.4でProperty Hooksが導入され、インターフェイスでもプロパティの読み取り（`get`）や書き込み（`set`）に関する要件を定義できるようになりました。

```php
interface UserInterface
{
    public string $name { get; }
}
```

https://wiki.php.net/rfc/property-hooks#interfaces

## インターフェイスを実装する

まずは、先ほどのインターフェイスを実装してみます。

```php
interface UserInterface
{
    public string $name { get; }
}

class User implements UserInterface
{
    public function __construct(
        public string $name,
    ) {}
}

$user = new User('naopusyu');

echo $user->name; // naopusyu
```

実装クラスでは、インターフェイスの要件を満たしていれば、Property Hooksを使う必要はありません。

## 読み取り・書き込みの要件を定義する

インターフェイスには、以下の3パターンでプロパティの要件を定義できます。

| 定義 | 要件 |
|:-|:-|
| `public string $name { get; }` | 読み取り可能 |
| `public string $name { set; }` | 書き込み可能 |
| `public string $name { get; set; }` | 読み取り・書き込み可能 |

読み取りだけを要件にしても、実装クラスのプロパティに書き込める場合があります。

```php
interface UserInterface
{
    public string $name { get; }
}

class User implements UserInterface
{
    public string $name;
}

$user = new User();
$user->name = 'naopusyu';

echo $user->name; // naopusyu
```

インターフェイスで定義しているのは、あくまで実装するクラスが満たすべき要件です。

また、読み取りだけが要件の場合は、`readonly`プロパティで実装することもできます。

```php
interface UserInterface
{
    public string $name { get; }
}

class User implements UserInterface
{
    public function __construct(
        public readonly string $name,
    ) {}
}
```

:::note warn
書き込みが要件に含まれる場合、`readonly`プロパティで実装すると致命的エラー（Fatal error）が発生します。
:::

```php
interface UserInterface
{
    public string $name { get; set; }
}

class User implements UserInterface
{
    public function __construct(
        public readonly string $name,
    ) {}
}
```

## まとめ

Property Hooksについては知っていましたが、その導入に伴い、インターフェイスにもプロパティを定義できることは知りませんでした。

具体的な実装方法については、PHPマニュアルに詳しく記載されています。

https://www.php.net/manual/ja/language.oop5.interfaces.php#language.oop5.interfaces.properties
