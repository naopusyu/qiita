---
title: PIE（PHP Installer for Extensions）はいったいなんなのか
tags:
  - PHP
  - Composer
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## PIEとは

PIE（PHP Installer for Extensions）は、PHPの拡張機能をインストールするためのツールです。

PHPの拡張機能のインストールに使われてきたPECLは非推奨となり、今後は後継のPIEの利用が推奨されています。

Composerと同じくPHAR形式で配布されています。Composerがプロジェクトで使うPHPライブラリを管理するのに対し、PIEはPHPの実行環境に拡張機能をインストールします。

拡張機能の取得にも、Composerと同じくPackagistを利用します。ソースコードの取得からビルド、インストールまで行えます。

https://www.php.net/manual/ja/install.pie.intro.php
https://github.com/php/pie
https://php.github.io/pie

## DockerでPIEを使う

今回は、配布されているPIEのバイナリをPHPのDockerイメージにコピーして、動作を確認します。

公開時点（2026年12月21日）では、PHP 8.6はリリース済みですが、今回インストールするXdebugの安定版がPHP 8.6に対応していないため、PHP 8.5を利用します。

```
FROM php:8.5-cli

COPY --from=ghcr.io/php/pie:bin /pie /usr/local/bin/pie

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        $PHPIZE_DEPS \
        unzip \
    && rm -rf /var/lib/apt/lists/*
```

Dockerイメージをビルドしてコンテナを起動したら、`pie --version` でバージョンを確認します。

```sh
docker build -t php-pie .

docker run --rm -it php-pie bash

pie --version
🥧 PHP Installer for Extensions (PIE) 1.6.4
```

続いて、Xdebugをインストールします。Composerと同じように、パッケージ名を指定します。

```sh
pie install xdebug/xdebug
```

最後に、`php -m` でXdebugが読み込まれていることを確認します。

```sh
php -m | grep xdebug
xdebug
```

PIEに対応しているほかの拡張機能は、Packagistの以下のページで確認できます。

https://packagist.org/extensions

## まとめ

今回は、PIEについて調べ、Docker環境で実際にPHPの拡張機能をインストールしてみました。

PECLの後継ということもあり、今後はPHPの拡張機能をインストールするときにPIEを使う機会が増えそうです。

PIEにどんな機能が追加されていくのかにも注目していきたいと思います。
