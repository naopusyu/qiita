---
title: PHPの非対称可視性とプロパティフックの違い
tags:
  - PHP
private: false
updated_at: '2026-12-23T07:05:51+09:00'
id: 4cf0f8cad10e2c7a16a7
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHP 8.4から以下の2つの機能が追加されました。

- **非対称可視性（Asymmetric Visibility）**
- **プロパティフック（Property Hooks）**

どちらもプロパティに関する機能ですが、違いが理解できていないため、今回はそれぞれの機能とその違いを整理していきます。

## 非対称可視性（Asymmetric Visibility）

非対称可視性は、プロパティの読み取りと書き込み（`set`）に対して、それぞれ異なるアクセス権を設定できる機能です。

https://www.php.net/manual/ja/language.oop5.visibility.php#language.oop5.visibility-members-aviz

PHP 8.3までは、プロパティのアクセス権を`public`、`protected`、`private`のいずれか指定していました。

そのため、クラスの外部からプロパティの読み取りを許可し、書き込みを制限したい場合は、以下のようにgetterを定義する必要がありました。

```php
class User
{
    private string $name = 'naopusyu';

    public function getName(): string
    {
        return $this->name;
    }
}

$user = new User();

echo $user->getName(); // naopusyu
```

PHP 8.4からは、非対称可視性を使って次のように書けます。

```php
class User
{
    public private(set) string $name = 'naopusyu';
}

$user = new User();

echo $user->name; // naopusyu

$user->name = 'mint'; // Fatal error: Uncaught Error: Cannot modify private(set) property
```

:::note info
`public private(set)`とプロパティに指定することで、クラスの外部からの読み取りは許可し、書き込みはクラスの内部に限定します。
:::

指定できる組み合わせとアクセスの範囲を表にまとめました。

| 指定 | 読み取り | 書き込み |
|:-|:-|:-|
| `public protected(set)` | どこからでも | 自クラス・親子クラス |
| `public private(set)` | どこからでも | 宣言したクラスのみ |
| `protected private(set)` | 自クラス・親子クラス | 宣言したクラスのみ |

PHP 8.5からは、staticプロパティに対しても非対称可視性を利用できるようになりました。

非対称可視性にはいくつかの注意点があります。

- 型付きプロパティであること
- 書き込みのアクセス権が読み取りのアクセス権より広くならない、上記の表のパターンは許可されるが、`protected public(set)`は構文エラーになる
- `private(set)`を指定したプロパティは、自動的に`final`になり、子クラスで再宣言できないこと

## プロパティフック（Property Hooks）

プロパティフックは、プロパティの読み取り（`get`）と書き込み（`set`）に対して、それぞれ実行する処理を定義する機能です。

https://www.php.net/manual/ja/language.oop5.property-hooks.php

PHP 8.3までは、プロパティへの代入時に値を加工する場合は、以下のようにgetterやsetterを定義していました。

```php
class User
{
    private string $name;

    public function getName(): string
    {
        return $this->name;
    }

    public function setName(string $name): void
    {
        $this->name = trim($name);
    }
}

$user = new User();

$user->setName('  naopusyu  ');

echo $user->getName(); // naopusyu
```

PHP 8.4からは、プロパティフックを使って次のように書けます。

```php
class User
{
    public string $name {
        get => $this->name;
        set => trim($value);
    }
}

$user = new User();

$user->name = '  naopusyu  ';

echo $user->name; // naopusyu
```

プロパティに対して直接代入しているように見えますが、代入時には、`set`フックが実行され、前後の空白が取り除かれます。
また、`$value`にはプロパティに代入しようとした値が渡されます。

`get`と`set`は必ず両方を定義する必要はありません。
上記のコード例なら、書き込み時の処理だけ変更したい場合は、以下のように`set`のみ定義することもできます。

```php
class User
{
    public string $name {
        set => trim($value);
    }
}
```

プロパティフックを利用する際の主な特徴は、以下の通りです。

- `get`、`set`をそれぞれ定義できる
- 型付きプロパティだけでなく、型のないプロパティにも利用できる
- staticプロパティには利用できない
- フック内でバリデーションや値の加工、メソッドの呼び出しなどができる

また、プロパティフックには2種類のプロパティがあります。

| 種類 | 特徴 |
|:-|:-|
| バックドプロパティ | 値を保持するプロパティ |
| 仮想プロパティ | 値を保持しないプロパティ |


### バックドプロパティ

バックドプロパティは、通常のプロパティと同様に値を保持するプロパティです。

```php
class User
{
    public string $name {
        get => $this->name;
        set => trim($value);
    }
}
```

`get`フックで、`$this->name`を参照しており、`$name`プロパティは実際に値を保持しています。

### 仮想プロパティ

仮想プロパティは、プロパティ自体は値を保持せず、フックによって値を生成するプロパティです。

```php
class User
{
    public string $firstName = 'Taro';
    public string $lastName = 'Yamada';

    public string $fullName {
        get => $this->firstName . ' ' . $this->lastName;
    }
}

$user = new User();

echo $user->fullName; // Taro Yamada

$user->firstName = 'Jiro';

echo $user->fullName; // Jiro Yamada
```

`$fullName`プロパティ自体は値を保持しておらず、読み取るたびに`get`フックによって値が生成されます。

## 2つの機能を組み合わせる

非対称可視性とプロパティフックを組み合わせて利用することもできます。

```php
class User
{
    public private(set) string $name {
        set => trim($value);
    }

    public function __construct(string $name)
    {
        $this->name = $name;
    }

    public function changeName(string $name): void
    {
        $this->name = $name;
    }
}

$user = new User('  naopusyu  ');

echo $user->name; // naopusyu

$user->changeName('  mint  ');

echo $user->name; // mint

$user->name = 'chocolate'; // Error
```

この例では、以下の2つの機能がそれぞれ動作しています。

- **非対称可視性** : `public private(set)`によって、クラスの外部からの直接的な書き込みを制限する
- **プロパティフック** : `set`フックによって、書き込み時に値の前後の空白を取り除く

コンストラクタや`changeName()`メソッドから`$name`プロパティに値を代入した場合にも、`set`フックが実行されます。

このように非対称可視性とプロパティフックを組み合わせることで、プロパティのアクセス権と読み書き時の処理をそれぞれ制御できます。

## まとめ

今回は、非対称可視性とプロパティフックの違いについて整理しました。

どちらも従来のgetterやsetterの実装を簡潔にできる機能ですが、それぞれ異なる役割をもっていました。

今後は、目的に応じて使い分けたり、組み合わせたりしていきたいです。
