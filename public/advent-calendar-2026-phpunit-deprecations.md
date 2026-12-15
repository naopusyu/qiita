---
title: PHPUnitで非推奨になった機能の詳細を確認する
tags:
  - PHP
  - PHPUnit
private: false
updated_at: '2026-12-15T07:08:02+09:00'
id: 4df8f60b3bc81d26aac5
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHPUnitのバージョンを上げる際に、非推奨になった機能を使っていないか確認が必要です。

PHPUnit自体で非推奨になった機能の詳細は、`--display-phpunit-deprecations`オプションで確認できます。

今回は、この`--display-phpunit-deprecations`オプションを使って実際に検証してみようと思います。

## 環境

- PHP 8.6.0
- PHPUnit 13.5.2

## 検証

最初に非推奨の機能を使ったサンプルコードを用意します。
今回は、PHPUnit 13で非推奨になった`any()`を使用します。

https://github.com/sebastianbergmann/phpunit/issues/6461

```php:SampleTest.php
<?php

use PHPUnit\Framework\TestCase;

interface Sample
{
    public function execute(): string;
}

class SampleTest extends TestCase
{
    public function testSample(): void
    {
        $mock = $this->createMock(Sample::class);

        $mock->expects($this->any()) // any がPHPUnit14で廃止される
            ->method('execute')
            ->willReturn('Hello World');

        $this->assertSame('Hello World', $mock->execute());
    }
}
```

### オプションを指定しない

まずは、オプションを指定せずにテストを実行します。

```sh
vendor/bin/phpunit SampleTest.php
PHPUnit 13.5.2 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.6.0

D                                                                   1 / 1 (100%)

Time: 00:00.001, Memory: 22.00 MB

OK, but there were issues!
Tests: 1, Assertions: 1, PHPUnit Deprecations: 1, PHPUnit Notices: 1.
```

実行結果に**D**が表示されます。
DはDeprecation（非推奨）を意味しており、非推奨の機能を使っていることが実行結果で分かるようになります。

ただし、この状態では、どの機能が非推奨なのかは分かりません。

### オプションを指定する

次にオプションを指定してテストを実行します。

```sh
vendor/bin/phpunit SampleTest.php --display-phpunit-deprecations
PHPUnit 13.5.2 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.6.0

D                                                                   1 / 1 (100%)

Time: 00:00.001, Memory: 22.00 MB

1 test triggered 1 PHPUnit deprecation:

1) SampleTest::testSample
The any() invoked count expectation is deprecated and will be removed in PHPUnit 14. Use a test stub instead or configure a real invocation count expectation.

/phpunit-deprecations/SampleTest.php:12

OK, but there were issues!
Tests: 1, Assertions: 1, PHPUnit Deprecations: 1, PHPUnit Notices: 1.
```

オプションを指定すると、どのテストで、どの非推奨の機能が使われているかを確認できます。

### 非推奨の機能を使っている場合に終了コードを変更する

`--display-phpunit-deprecations`オプションは、非推奨の詳細を表示するためのオプションです。
テストが通っても、PHPUnitの非推奨の機能を使っている場合に、CIを失敗させたいときは、`--fail-on-phpunit-deprecation`オプションを指定します。

それぞれのテスト実行直後に`echo $?`で終了コードを確認します。

```sh
vendor/bin/phpunit SampleTest.php --display-phpunit-deprecations

~~省略~~

echo $?
0

vendor/bin/phpunit SampleTest.php --display-phpunit-deprecations --fail-on-phpunit-deprecation

~~省略~~

echo $?
1
```

### phpunit.xmlで指定する

毎回オプションを指定するのではなく、phpunit.xmlに設定することもできます。

```xml:phpunit.xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
    displayDetailsOnPhpunitDeprecations="true"
    failOnPhpunitDeprecation="true"
>
</phpunit>
```

```sh
vendor/bin/phpunit SampleTest.php
PHPUnit 13.5.2 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.6.0
Configuration: /phpunit-deprecations/phpunit.xml

D                                                                   1 / 1 (100%)

Time: 00:00.001, Memory: 22.00 MB

1 test triggered 1 PHPUnit deprecation:

1) SampleTest::testSample
The any() invoked count expectation is deprecated and will be removed in PHPUnit 14. Use a test stub instead or configure a real invocation count expectation.

/phpunit-deprecations/SampleTest.php:12

OK, but there were issues!
Tests: 1, Assertions: 1, PHPUnit Deprecations: 1, PHPUnit Notices: 1.
```

## まとめ

PHPUnitのバージョンを上げるタイミングではなく、
オプションを設定して普段から非推奨になった機能を確認しておくことで、
いざバージョンを上げるときに対応する箇所を減らすことができそうです。
