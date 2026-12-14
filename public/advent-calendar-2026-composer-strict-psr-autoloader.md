---
title: Composer 2.11でPSR-4違反時にコマンドを異常終了させる設定が追加された
tags:
  - PHP
  - Composer
private: false
updated_at: '2026-12-14T07:06:08+09:00'
id: 41c1281d36afbf0773de
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Composer 2.11で`strict-psr-autoloader`設定が追加されました。
今回は、この設定がどのように動くか検証してみます。

## 環境

- PHP 8.6.0
- Composer 2.11.4

## strict-psr-autoloaderとは

PSR-0・PSR-4に準拠していないファイルが見つかったときに、`composer install`、`composer update`、`composer dump-autoload`を異常終了させるための設定です。
この設定を使うには、`optimize-autoloader`または`classmap-authoritative`を有効にする必要があります。

https://getcomposer.org/doc/06-config.md?utm_source=chatgpt.com#strict-psr-autoloader

これまでは、同じ挙動にするためにコマンドを実行するたびにオプションを指定する必要がありました。
Composer 2.11からは、composer.jsonの`config`に`strict-psr-autoloader`を設定しておけば、毎回オプションを指定する必要がなくなります。

なお、従来のオプションはコマンドによって異なります。

```sh
composer install --optimize-autoloader --strict-psr-autoloader

composer update --optimize-autoloader --strict-psr-autoloader

composer dump-autoload --optimize --strict-psr
```

`--strict-psr-autoloader`オプションはComposer 2.10で、`--strict-psr`オプションはComposer 2.4で追加されました。

## composer.jsonの設定

composer.jsonに以下の設定を追加することで有効になります。

```json:composer.json
{
    "config": {
        "optimize-autoloader": true,
        "strict-psr-autoloader": true
    }
}
```

この設定を追加すると、PSR-0・PSR-4に準拠していないファイルが見つかった場合にコマンドが異常終了します。

## 検証

:::note info
PSR-0もチェックの対象となりますが、今回はPSR-4のみで検証を行います。
:::

PSR-4違反があるときに、コマンドが実際に異常終了するか検証してみます。

まず、composer.jsonにオートロードの設定を追加します。

```json:composer.json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/"
        }
    }
}
```

つぎに、準拠していないファイルを用意します。

```php:app/Models/User.php
<?php

namespace App\Model; // PSR-4違反

class User
{
}
```

ディレクトリ名は`Models`ですが、名前空間は`App\Model`にしています。
この不一致がPSR-4違反になります。

この状態で`composer dump-autoload`を実行し、直後に`echo $?`で終了コードを確認します。

```sh
composer dump-autoload
Generating optimized autoload files
Class App\Model\User located in ./app/Models/User.php does not comply with psr-4 autoloading standard (rule: App\ => ./app). Skipping.
Generated optimized autoload files containing 1 classes

echo $?
1
```

試しに`strict-psr-autoloader`を`false`に変更して、同じ手順で確認してみます。

```sh
composer dump-autoload
Generating optimized autoload files
Class App\Model\User located in ./app/Models/User.php does not comply with psr-4 autoloading standard (rule: App\ => ./app). Skipping.
Generated optimized autoload files containing 1 classes

echo $?
0
```

設定を有効にするとコマンドは異常終了し、無効にすると同じPSR-4違反のメッセージが表示されても正常終了しました。

`composer install`と`composer update`でも、同じPSR-4違反がある状態で、設定を有効無効でそれぞれの終了コードを確認しました。
`composer dump-autoload`の結果とあわせて、以下の表にまとめます。

| コマンド | 無効 | 有効 |
|:-|:-:|:-:|
| `composer install` | 0 | 6 |
| `composer update` | 0 | 6 |
| `composer dump-autoload` | 0 | 1 |

この結果から終了コードが`0`以外であれば、異常終了と判定できます。

## まとめ

Composer 2.11では、`composer.json`に`strict-psr-autoloader`の設定を追加することで、PSR-0・PSR-4違反が見つかったときにコマンドを異常終了させられます。

小さいことですが、コードの不備を早期発見するためにも、有効にしておきたい設定の1つですね。
