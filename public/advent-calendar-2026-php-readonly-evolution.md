---
title: PHP 8.1から8.6までのreadonlyの進化の歴史
tags:
  - PHP
private: false
updated_at: '2026-12-22T07:07:55+09:00'
id: 38617efe0f80f6adc1bf
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

https://www.php.net/manual/ja/language.oop5.properties.php#language.oop5.properties.readonly-properties

## PHP 8.1：プロパティ単位で再代入を禁止

初期化後にプロパティへの再代入を禁止できるようになった。

PHP 8.0までは、外部からの変更は防げるが、内部からの変更は防げない。

```php
class User
{
    public function __construct(
        private string $name,
    ) {}

    public function getName(): string
    {
        return $this->name;
    }
}
```

PHP 8.1からは、getterを用意する必要がなくなり、PHP自身が再代入を禁止してくれる。

```php
class User
{
    public function __construct(
        public readonly string $name,
    ) {}
}

$user = new User('Alice');

echo $user->name; // Alice

$user->name = 'Bob'; // Error
```

当初の主な制約

- 型宣言は必須
- staticプロパティは定義できない
- プロパティの宣言時にデフォルト値は指定できない
- プロパティを宣言したクラスのメソッドから、未初期化のプロパティに1度だけ代入できる

https://wiki.php.net/rfc/readonly_properties_v2

## PHP 8.2：クラス単位でreadonlyを宣言

クラス単位でreadonlyを指定できるようになった。

PHP 8.1では、readonlyをプロパティごとに指定した。

```php
class User
{
    public function __construct(
        public readonly int $id,
        public readonly string $name,
        public readonly string $email,
    ) {}
}
```

PHP 8.2からは、クラスにreadonlyを指定すると、宣言したすべてのプロパティがreadonlyになり、動的プロパティの追加も禁止される。

```php
readonly class User
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
    ) {}
}
```

DTOやValue Objectを定義するときに便利になった。

https://wiki.php.net/rfc/readonly_classes

## PHP 8.3：clone時の再初期化を許可

clone時にreadonlyプロパティを再初期化できるようになった。

PHP 8.2までは、`__clone()`の中でも再代入できなかった。

PHP 8.3からは、`__clone()`の実行中に各readonlyプロパティを1度だけ再初期化できる。

```php
readonly class Event
{
    public function __construct(
        public DateTime $date,
    ) {}

    public function __clone(): void
    {
        $this->date = clone $this->date;
    }
}

$event = new Event(new DateTime());
$cloned = clone $event; // PHP 8.2: Error: Cannot modify readonly property Event::$date

var_dump($event->date === $cloned->date); // PHP 8.3: bool(false)
```

同じRFCでは、readonlyではないクラスがreadonlyクラスを継承できるようにする案も出されたが、否決された。

https://wiki.php.net/rfc/readonly_amendments

### 補足：PHP 8.5のClone With

PHP 8.5で導入されたClone Withを使うと、変更したいプロパティだけを指定して、readonlyプロパティを持つオブジェクトのコピーを作れる。

```php
readonly class User
{
    public function __construct(
        public int $id,
        public string $name,
    ) {}

    public function withName(string $name): self
    {
        return clone($this, [
            'name' => $name,
        ]);
    }
}

$user = new User(1, 'Alice');
$updated = $user->withName('Bob');

echo $user->name;    // Alice
echo $updated->name; // Bob
```

https://wiki.php.net/rfc/clone_with_v2

## PHP 8.4：子クラスからの初期化を許可

非対称可視性の導入に伴い、子クラスからもreadonlyプロパティを初期化できるようになった。

| バージョン | 書き込み可視性 |
|:-|:-|
| PHP 8.1 〜 PHP 8.3 | private(set)相当 |
| PHP 8.4〜 | protected(set) |

PHP 8.3まではエラーになるが、PHP 8.4からは子クラスで初期化ができる。

```php
class User
{
    public readonly string $name;
}

class Admin extends User
{
    public function __construct(string $name)
    {
        $this->name = $name;
    }
}

$admin = new Admin('Alice');
```

初期化できる範囲を宣言元のクラスに限定するには、`private(set)`を明示する。

```php
class User
{
    public private(set) readonly string $name;
}
```

https://wiki.php.net/rfc/asymmetric-visibility-v2

## PHP 8.6：プロパティ宣言時のデフォルト値を許可

readonlyプロパティの宣言時にデフォルト値を指定できるようになった。

PHP 8.5までは、readonlyプロパティの宣言時にデフォルト値を指定できなかった。

```php
readonly class Config
{
    public int $timeout;

    public function __construct()
    {
        $this->timeout = 30;
    }
}
```

PHP 8.6からは、プロパティの宣言時にデフォルト値を指定できる。

```php
readonly class Config
{
    public int $timeout = 30;
}
```

ただし、デフォルト値の指定自体が初期化になるため、コンストラクタで上書きすることはできない。

https://wiki.php.net/rfc/readonly_property_defaults
