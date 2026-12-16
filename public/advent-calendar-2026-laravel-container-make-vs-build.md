---
title: Laravelのmake()とbuild()は何が違うのか
tags:
  - PHP
  - Laravel
private: false
updated_at: '2026-12-17T01:32:55+09:00'
id: e3b14daf49b4b9a53837
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Laravelのサービスコンテナからインスタンスを取得する際に`make()`メソッドを利用することがあります。
サービスコンテナには、この`make()`メソッド以外にも、`build()`メソッドが用意されていることに気付きました。

どちらもインスタンスを取得できるメソッドではあるんですが、どのような違いがあるのでしょうか？

今回は、`make()`メソッド、`build()`メソッドの違いを動かしながら確認していきます。

## 環境

- PHP 8.6.0
- Laravel 13.48.0

## make()とbuild()

以下のようなシンプルなクラスを用意します。

```php
class Sample
{
}
```

この`Sample`クラスのインスタンスを`make()`メソッドと`build()`メソッドを使って取得します。

```php
$make = app()->make(Sample::class);
$build = app()->build(Sample::class);

var_dump($make);
var_dump($build);

// 実行結果
object(Sample)#681 (0) {
}
object(Sample)#682 (0) {
}
```

実行するとどちらのメソッドも`Sample`クラスのインスタンスを取得することができました。

この使い方であれば違いは見られません。

では、サービスコンテナにバインディングを登録した場合はどうなるのか？

## バインディングによる違い

以下のようなインターフェイスとクラスを用意し、`bind()`メソッドを使って、サービスコンテナに登録します。

```php
interface SampleInterface
{
}

class Sample implements SampleInterface
{
}

app()->bind(SampleInterface::class, Sample::class);
```

まずは、`make()`メソッドを実行します。

```php
$make = app()->make(SampleInterface::class);

var_dump($make);

// 実行結果
object(Sample)#682 (0) {
}
```

`SampleInterface`を指定していますが、サービスコンテナに登録されている`Sample`クラスのインスタンスが取得できました。

次に`build()`メソッドを実行してみます。

```php
$build = app()->build(SampleInterface::class);

var_dump($build);

// 実行結果
Illuminate\Contracts\Container\BindingResolutionException

Target [SampleInterface] is not instantiable.
```

`build()`メソッドでは例外が発生しました。

以上のことから、`make()`メソッドはサービスコンテナの登録情報をもとにインスタンスを取得するのに対して、
`build()`メソッドは渡された型自体のバインディングを参照せず、その型のインスタンスを生成しようとします。

そのため、インスタンスを生成することができないインターフェイスを指定すると例外が発生します。

## singletonによる違い

次に`singleton()`メソッドを使った場合の動作を確認します。

以下のコードを用意し、`singleton()`メソッドを使って、サービスコンテナに登録します。

```php
class Sample
{
}

app()->singleton(Sample::class);
```

まずは`make()`メソッドを2回実行し、取得したインスタンスを比較してみます。

```php
$make1 = app()->make(Sample::class);
$make2 = app()->make(Sample::class);

var_dump($make1 === $make2);

// 実行結果
bool(true)
```

結果はtrueになったので、同じインスタンスを取得したことになります。

次に`build()`メソッドでも同様に確認してみます。

```php
$build1 = app()->build(Sample::class);
$build2 = app()->build(Sample::class);

var_dump($build1 === $build2);

// 実行結果
bool(false)
```

結果はfalseでした。
`singleton()`メソッドを使って登録しているにも関わらず、`build()`メソッドの場合は異なるインスタンスが取得できました。

これは、`make()`メソッドはサービスコンテナに保持しているインスタンスを再利用する動きに対して、
`build()`メソッドはサービスコンテナに保持しているインスタンスを使わずに新しいインスタンスを生成しているようです。

## コンストラクタの依存関係の解決

最後にコンストラクタの依存関係がある場合の動作を確認します。

```php
interface SampleInterface
{
}

class Sample implements SampleInterface
{
}

class SampleService
{
    public function __construct(
        public SampleInterface $sample,
    ) {
    }
}

app()->bind(SampleInterface::class, Sample::class);
```

それぞれのメソッドを使って、`SampleService`クラスのインスタンスを取得してみます。

```php
$make = app()->make(SampleService::class);
$build = app()->build(SampleService::class);

var_dump($make->sample instanceof Sample);
var_dump($build->sample instanceof Sample);

// 実行結果
bool(true)
bool(true)
```

どちらの方法でも、コンストラクタの依存関係が解決され、`$sample`に`Sample`クラスのインスタンスが渡されました。

先ほど、`build()`メソッドは渡された型自体のバインディングを参照せずにインスタンスを生成することを確認しました。
コンストラクタの依存関係を解決する際は、サービスコンテナの登録情報を参照します。

つまり、`build()`メソッドは単純に`new`を使ってインスタンスを生成するだけのメソッドではないことがわかりました。

## まとめ

今回は、Laravelのサービスコンテナに用意されている`make()`メソッドと`build()`メソッドの違いを確認しました。

確認した内容をまとめると、以下のようになります。

| | make() | build() |
|:-|:-:|:-:|
| 新しいインスタンスの生成 | 必要に応じて生成する | 生成する |
| 生成対象のサービスコンテナの登録情報の参照 | する | しない |
| 生成対象のsingletonによるインスタンスの再利用 | する | しない |
| コンストラクタの依存関係の解決 | する | する |

普段は`make()`メソッドを利用することがほとんどですが、`build()`メソッドとの違いを確認することで、
サービスコンテナの仕組みについて少し理解が深まりました。

