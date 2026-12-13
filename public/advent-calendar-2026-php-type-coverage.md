---
title: PHPStanとPestで型カバレッジを計測してみる
tags:
  - PHP
  - PHPStan
  - pest
private: false
updated_at: '2026-12-13T11:14:26+09:00'
id: 1df4955db220fedf0bb5
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHPの型カバレッジを計測するツールはいくつかあります。

今回は、PHPStanとPestを利用して型カバレッジを計測してみます。

## 型カバレッジとは

コード内の型情報の網羅率を示す指標です。

テストによってコードがどれくらい実行されたかを示すコードカバレッジに対し、型カバレッジは、引数・戻り値・プロパティなどの型宣言の網羅率を示します。

## 環境

- PHP 8.6.0
- PHPStan 2.4.0
- Pest 5.4.0

今回計測に使うサンプルコードはこちらです。

```php:src/User.php
<?php

declare(strict_types=1);

class User
{
    private string $name;
    private $age;

    public function setName(string $name): void
    {
        $this->name = $name;
    }

    public function getName(): string
    {
        return $this->name;
    }

    public function setAge($age)
    {
        $this->age = $age;
    }

    public function getAge()
    {
        return $this->age;
    }
}
```

## PHPStanで型カバレッジを計測する

PHPStanには型カバレッジを計測する機能はないので、拡張パッケージの`tomasvotruba/type-coverage`を利用します。

https://github.com/TomasVotruba/type-coverage

```sh
composer require --dev tomasvotruba/type-coverage
```

今回使うバージョンは次の通りです。

```sh
composer show | grep tomasvotruba/type-coverage
tomasvotruba/type-coverage          2.5.1  Measure type coverage of your project
```

インストール後、phpstan.neonを作成し、以下の内容を追加します。

```neon
includes:
    - vendor/tomasvotruba/type-coverage/config/extension.neon

parameters:
    level: 0
    paths:
        - src
    type_coverage:
        return: 100
        param: 100
        property: 100
```

type_coverageが専用の設定です。
それぞれの意味は以下の通りです。

- return : 戻り値の型
- param : 引数の型
- property : プロパティの型

数値で最低基準を設定できます。（今回は100にしているので全ての箇所に型情報を書かないとエラーです。）

:::note info
計測はフルパスの指定のみです。コマンド実行時に特定のファイルだけを指定しても計測できません。

詳しくは以下を参照してください。
https://github.com/TomasVotruba/type-coverage#full-paths-only
:::

設定したので実行します。

```sh
vendor/bin/phpstan analyse -c phpstan.neon
 1/1 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100%

 ------ ---------------------------------------------------------------------------------------------------------------
  Line   User.php
 ------ ---------------------------------------------------------------------------------------------------------------
  8      Out of 2 possible property types, only 1 - 50.0 % actually have it. Add more property types to get over 100 %
         🪪  typeCoverage.propertyTypeCoverage
  20     Out of 2 possible param types, only 1 - 50.0 % actually have it. Add more param types to get over 100 %
         🪪  typeCoverage.paramTypeCoverage
  20     Out of 4 possible return types, only 2 - 50.0 % actually have it. Add more return types to get over 100 %
         🪪  typeCoverage.returnTypeCoverage
  25     Out of 4 possible return types, only 2 - 50.0 % actually have it. Add more return types to get over 100 %
         🪪  typeCoverage.returnTypeCoverage
 ------ ---------------------------------------------------------------------------------------------------------------



 [ERROR] Found 4 errors
```

想定通りです。プロパティ、引数、戻り値の型情報が不足している箇所でエラーになりました。

型情報を追加してから、再度実行してみると、エラーは消えました。

```sh
vendor/bin/phpstan analyse -c phpstan.neon
 1/1 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100%



 [OK] No errors
```

## Pestで型カバレッジを計測する

Pestも専用のプラグインを利用します。

https://github.com/pestphp/pest-plugin-type-coverage

https://pestphp.com/docs/type-coverage


```sh
composer require pestphp/pest-plugin-type-coverage --dev
```

今回使うバージョンは次の通りです。

```sh
composer show | grep pestphp/pest-plugin-type-coverage
pestphp/pest-plugin-type-coverage   5.1.2  The Type Coverage plugin for Pest PHP.
```

インストール後、設定することは特にないので実行します。

:::note info
型カバレッジの計測にテストコードを書く必要はありません。
:::


```sh
vendor/bin/pest --type-coverage

  src/User.php ........................................ pr8, pa20, rt20, rt25 25%
  ───────────────────────────────────────────────────────────────────────────────
                                                            (0.12s) Total: 25.0 %
```

Pestでも、型情報が不足している箇所が表示されました。

同じように型情報を追加してもう一度実行すると、型カバレッジは100%になりました。


```sh
vendor/bin/pest --type-coverage

  src/User.php ............................................................. 100%
  ───────────────────────────────────────────────────────────────────────────────
                                                           (0.12s) Total: 100.0 %
```

## 実はPestもPHPStanを利用している

Pestの`pest-plugin-type-coverage`のcomposer.jsonを見ると、今回使ったPHPStanの拡張パッケージを使っていました。
つまり、出力結果が異なるだけで、計測はPest独自ではなかったわけです。

https://github.com/pestphp/pest-plugin-type-coverage/blob/v5.1.2/composer.json#L20-L21

## まとめ

今回は、PHPStanとPestを使って型カバレッジを計測しました。

それぞれ異なるツールではありますが、内部では同じパッケージ（`tomasvotruba/type-coverage`）を使っていることがわかったので、
どちらのツールを使うかは好みかもしれません。

コードカバレッジとは別に型カバレッジもコード品質を測る指標の一つとして活用できそうです。
