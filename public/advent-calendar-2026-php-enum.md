---
title: 改めて理解するPHPのEnum
tags:
  - PHP
  - enum
private: false
updated_at: '2026-12-08T01:24:00+09:00'
id: 9c81e889a5b24a96d24d
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

以前、`myclabs/php-enum`からPHPのEnumに置き換える記事を書きました。

https://zenn.dev/naopusyu/articles/3721b99e0e30cd

それから5年経過し、2026年11月19日にPHP 8.6がリリースされ、
当時の新機能だったEnumも、今では当たり前の機能になっています。
そんな今だからこそ、PHPのEnumを改めて理解していきます。

## PHPのEnumとは何か

PHPマニュアルに書かれていることを引用します。
https://www.php.net/manual/ja/language.enumerations.overview.php

> 列挙型(Enumerations) またはEnumを使うと、開発者は取りうる値を限定した独自の型を定義できます。これによって、"不正な状態を表現できなくなる" ので、ドメインモデルを定義する時に特に役立ちます。
> 列挙型は、多くのプログラミング言語に備わっており、様々な異なる機能があります。PHPでは、列挙型は特別な種類のオブジェクトです。列挙型そのものはクラスですし、そこで定義されるcaseは全て、そのクラスのシングルトンオブジェクトです。これは、列挙型で定義されるcaseは有効なオブジェクトであり、型チェックを含む、オブジェクトが使えるあらゆる場所で使えるということです。

重要なポイントとして、次の4つがあります。

- 取りうる値を限定した独自の型を定義できる
- 不正な状態を表現できなくなる
- 列挙型そのものはクラスである
- 定義されるcaseはすべて、そのクラスのシングルトンオブジェクトである

```php
enum Status
{
    case Active;
    case Inactive;
}

function updateStatus(Status $status): void
{
    // ステータスを更新する処理
}

updateStatus(Status::Active); // OK
updateStatus('active');       // TypeError
```

`Status`という独自の型を定義することで、`updateStatus()`の引数には`Status`に定義されたcaseのみを渡すことができ、不正な値を渡すことを防げます。

さらにEnumそのものがクラスであり、各caseがそのクラスのシングルトンオブジェクトであることも確認できます。

```php
var_dump(class_exists(Status::class));         // true

var_dump(Status::Active instanceof Status);    // true
var_dump(Status::Active === Status::Active);   // true
var_dump(Status::Active === Status::Inactive); // false
```

## PHPのEnumの基本仕様

次に、PHPのEnumの基本仕様を見ていきます。

### Pure EnumとBacked Enum

PHPのEnumには、**Pure Enum**と**Backed Enum**の2種類があります。

- スカラー値を持たないcaseを**Pure Case**と呼び、Pure Caseのみを含むEnumをPure Enumと呼びます。
- `int`型または`string`型の値を持つcaseを**Backed Case**と呼び、Backed Caseのみを含むEnumをBacked Enumと呼びます。

先ほどのサンプルコードで書いた`Status`はPure Enumに該当します。
`Status`をBacked Enumとして定義する場合は、次のように書きます。

```php
enum Status: string
{
    case Active = 'active';
    case Inactive = 'inactive';
}
```

それぞれのEnumの各caseは読み取り専用の`name`プロパティを持っています。

```php
echo Status::Active->name; // Activeと表示
```

Backed Enumの各caseは読み取り専用の`value`プロパティを持っています。

```php
echo Status::Active->value; // activeと表示
```

ここで注意すべき点がいくつかあります。

- Pure Enum、Backed Enumともにcase名はユニークである必要があります。
- Backed Enumに指定できる型は`int`または`string`のどちらか1つだけです（`int|string`のようなUnion型は指定できません）。
- Backed Enumの各caseの値はユニークである必要があります。
- Backed Enumの各caseの値は明示的に指定する必要があります（整数値の自動採番は行われません）。

### caseの取得

それぞれのEnumのcaseはPHPのEnumに標準で用意されているstaticメソッドを使うことで取得することができます。

| メソッド | 用途 |
|:-|:-|
| `cases()` | すべてのcaseを取得 |
| `from()` | 値に対応するcaseを取得 |
| `tryFrom()` | 値に対応するcaseを取得 |

これらのメソッドはPHPの標準インターフェイス（`UnitEnum`、`BackedEnum`）によって提供されています。
https://www.php.net/manual/ja/class.unitenum.php

https://www.php.net/manual/ja/class.backedenum.php

これらのインターフェイスはEnumを定義したときに自動で実装されるため、直接利用する必要はありません。

#### cases()

`cases()`は、定義しているすべてのcaseを宣言された順番で配列として取得します。

:::note info
Pure Enum、Backed Enumどちらでも利用できます。
:::

```php
var_dump(Status::cases());

// 出力結果
array(2) {
  [0]=>
  enum(Status::Active)
  [1]=>
  enum(Status::Inactive)
}
```

#### from()・tryFrom()

`from()`と`tryFrom()`は、値から対応するcaseを取得します。

:::note info
Backed Enumのみ利用できます。
:::

```php
var_dump(Status::from('active'));
var_dump(Status::tryFrom('active'));

// 出力結果
enum(Status::Active)
enum(Status::Active)
```

2つのメソッドの違いは、対応するcaseが存在しないときの挙動です。

- `from()`では、対応するcaseが存在しない場合に`ValueError`例外が発生します。
- `tryFrom()`は、対応するcaseが存在しない場合に`null`を返します。

### メソッドの定義

PHPのEnumでは、クラスと同様にインスタンスメソッドとstaticメソッドを定義できます。

インスタンスメソッドとstaticメソッドには、`public`、`private`、`protected`を指定できます。
ただし、PHPのEnumは継承ができないため、`private`と`protected`は実質的に同じ意味になります。

#### インスタンスメソッド

```php
enum Status
{
    case Active;
    case Inactive;

    public function label(): string
    {
        return match ($this) {
            self::Active => '有効',
            self::Inactive => '無効',
        };
    }
}

echo Status::Active->label(); // 有効
```

メソッド内では`$this`を使って、呼び出し元のcaseを参照できます。

#### staticメソッド

```php
enum Status
{
    case Active;
    case Inactive;

    public static function default(): self
    {
        return self::Active;
    }
}

var_dump(Status::default()); // enum(Status::Active)
```

### インターフェイスの実装

クラスと同様にインターフェイスを実装することもできます。
インターフェイスを実装した場合、すべてのcaseがそのインターフェイスを実装したオブジェクトとして扱われます。

```php
interface HasLabel
{
    public function label(): string;
}

enum Status implements HasLabel
{
    case Active;
    case Inactive;

    public function label(): string
    {
        return match ($this) {
            self::Active => '有効',
            self::Inactive => '無効',
        };
    }
}

var_dump(Status::Active instanceof HasLabel);   // true
var_dump(Status::Inactive instanceof HasLabel); // true
```

### マジックメソッド

PHPのEnumで利用できるマジックメソッドは、次のとおりです。

- `__call()`
- `__callStatic()`
- `__invoke()`
- `__debugInfo()`

`__debugInfo()`はPHP 8.6から利用できるようになりました。そのほかの3つはPHP 8.1から利用できます。

```php
enum Status: string
{
    case Active = 'active';
    case Inactive = 'inactive';

    public function __debugInfo(): array
    {
        return [
            'name' => $this->name,
            'value' => $this->value,
            'isActive' => $this === self::Active,
        ];
    }
}

var_dump(Status::Active);

// 出力結果
enum(Status::Active) (3) {
  ["name"]=>
  string(6) "Active"
  ["value"]=>
  string(6) "active"
  ["isActive"]=>
  bool(true)
}
```

### トレイトの利用

クラスと同様にトレイトを利用できます。
ただし、Enumにはプロパティを定義できないため、プロパティを持つトレイトは利用できません。

```php
trait HasValues
{
    public static function values(): array
    {
        return array_map(
            fn (self $case) => $case->value,
            self::cases(),
        );
    }
}

enum Status: string
{
    use HasValues;

    case Active = 'active';
    case Inactive = 'inactive';
}

var_dump(Status::values());

// 出力結果
array(2) {
  [0]=>
  string(6) "active"
  [1]=>
  string(8) "inactive"
}
```

### 定数の定義

PHPのEnumでは、クラスと同様に定数を定義できます。

また、定数にはEnum自身のcaseを指定することもできます。

```php
enum Status
{
    case Active;
    case Inactive;

    public const LABEL = 'ステータス';
    public const Default = self::Active;
}

echo Status::LABEL; // ステータス

var_dump(Status::Default); // enum(Status::Active)
var_dump(Status::Default === Status::Active); // true
```

上記のサンプルコードのように、`Default`は`Active`の別名として利用できます。
別名でcaseを取得しても、`name`プロパティは元のcase名を返します。

```php
echo Status::Default->name; // Active
```

ただし、定数はcaseではないため、`cases()`で取得する配列には含まれません。

```php
var_dump(Status::cases());

// 出力結果
array(2) {
  [0]=>
  enum(Status::Active)
  [1]=>
  enum(Status::Inactive)
}
```

#### 型付き定数

PHP 8.3からは、クラスと同様にEnumで定義する定数にも型を指定できるようになりました。

```php
enum Status
{
    case Active;
    case Inactive;

    public const string LABEL = 'ステータス';
    public const self Default = self::Active;
}
```

`self`を指定することで、定数の型をEnum自身に限定することもできます。

### Enumと定数式

PHPのEnumのcaseは定数式で利用できます。

例えば、クラスの定数やプロパティの初期値、メソッドの引数のデフォルト値として指定できます。

この書き方はPHP 8.1から利用できます。

```php
enum Status
{
    case Active;
    case Inactive;
}

class User
{
    public const DEFAULT_STATUS = Status::Active;

    public Status $status = Status::Active;

    public function changeStatus(
        Status $status = Status::Inactive
    ): void {
        $this->status = $status;
    }
}
```

#### Backed Enumの値に定数を利用する

PHP 8.1では、Backed Enumのcaseの値にリテラル（`1`のような数値、`'active'`のような文字列）、
またはリテラルのみで構成された式（`1 + 1`のような式）を指定する必要がありました。
PHP 8.2からは定数も利用できるようになりました。

```php
enum Status: string
{
    case Active = self::ACTIVE_VALUE;
    case Inactive = self::INACTIVE_VALUE;

    private const ACTIVE_VALUE = 'active';
    private const INACTIVE_VALUE = 'inactive';
}

echo Status::Active->value; // active
```

#### 定数式でname・valueプロパティを利用する

PHP 8.2からは定数式でEnumの`name`・`value`プロパティを参照できるようになりました。

```php
enum Status: string
{
    case Active = 'active';
    case Inactive = 'inactive';
}

class User
{
    public const DEFAULT_STATUS_NAME = Status::Active->name;
    public const DEFAULT_STATUS_VALUE = Status::Active->value;
}

echo User::DEFAULT_STATUS_NAME;  // Active
echo User::DEFAULT_STATUS_VALUE; // active
```

## PHPのEnumでできないこと

ここまでPHPのEnumの基本仕様を見てきました。
PHPのEnumにはクラスと共通する仕様が多くありますが、次のような制約があります。

- プロパティの定義（`static`を含む）
- `new`によるインスタンスの生成
- クラスやEnumの継承
- `clone`によるインスタンスの複製
- 一部のマジックメソッドの定義
- プロパティを持つトレイトの利用

詳細はPHPマニュアルを参照してください。

https://www.php.net/manual/ja/language.enumerations.object-differences.php

## まとめ

今回は、PHP 8.1で追加されたEnumについて、改めて基本仕様を整理しました。

PHP 8.1でEnumが導入されて以降も、バージョンアップで少しずつ機能が加わっています。

こうして基本仕様を整理すると理解も深まるので、今後のバージョンアップにも注目していきたいです。
