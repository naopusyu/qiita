---
title: Flociを使ってPHPからS3のファイル操作を行ってみる
tags:
  - PHP
  - floci
private: false
updated_at: '2026-12-09T07:07:55+09:00'
id: 408e3e1e636739f5e064
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

過去にlocalstack、versitygwを使ってローカル環境でS3のファイル操作を行いました。

https://zenn.dev/naopusyu/articles/b2447fcefc76ed

https://zenn.dev/kaonavi/articles/43b8fb21c5400e

今回はAWSのサービスをローカル環境でエミュレートできるFlociを使って、同様にPHPからS3のファイル操作を行ってみます。

https://floci.io/floci/

## 環境

- PHP 8.6.0

## 準備

### Flociの環境を用意

```yaml:compose.yaml
services:
  floci:
    image: floci/floci:2.5.0
    ports:
      - "4566:4566"
    environment:
      FLOCI_DEFAULT_REGION: ap-northeast-1
```

- Flociは執筆時点の最新バージョンである2.5.0を使う
- リージョンは東京リージョン（`ap-northeast-1`）を指定
- 今回は永続化の設定は入れていない

### PHPのサンプルコード

PHPからS3を操作のために`aws/aws-sdk-php`をインストールする。

```sh
$ composer require aws/aws-sdk-php
```

今回はバージョン3.408.1を使います。

```sh
$ composer show | grep aws-sdk-php
aws/aws-sdk-php               3.408.1 AWS SDK for PHP - Use Amazon Web Services in your PHP project
```

```php:s3.php
<?php

require_once 'vendor/autoload.php';

use Aws\S3\S3Client;
use Aws\S3\Exception\S3Exception;

$config = [
    'region' => 'ap-northeast-1',
    'version' => 'latest',
    'endpoint' => 'http://127.0.0.1:4566',
    'credentials' => [
        'key' => 'dummy',
        'secret' => 'dummy',
    ],
    'use_path_style_endpoint' => true,
];

$s3 = new S3Client($config);

$bucket = 'local-test'; // バケット名
$file = 'hello.txt'; // ファイル名

// バケットの存在を確認し、なければ作成する
try {
    $s3->headBucket(['Bucket' => $bucket]);
    echo "Bucket '{$bucket}' 存在する。" . PHP_EOL;
} catch (S3Exception $e) {
    echo "Bucket '{$bucket}' 存在しない。作成中..." . PHP_EOL;
    $s3->createBucket(['Bucket' => $bucket]);
    $s3->waitUntil('BucketExists', ['Bucket' => $bucket]);
    echo "Bucket '{$bucket}' 作成完了。" . PHP_EOL;
}

// アップロード
$result = $s3->putObject([
    'Bucket' => $bucket,
    'Key' => $file,
    'Body' => 'hello world!!',
]);

echo 'ファイルのURL => ' . $result['ObjectURL'] . PHP_EOL;

// 内容の取得
$result = $s3->getObject([
    'Bucket' => $bucket,
    'Key' => $file,
]);

echo 'ファイルの内容 => ' . $result['Body'] . PHP_EOL;

// --delete を指定した場合だけファイルを削除する
if (in_array('--delete', $argv, true)) {
    $object = [
        'Bucket' => $bucket,
        'Key' => $file,
    ];
    $s3->deleteObject($object);
    $s3->waitUntil('ObjectNotExists', $object);
    echo "削除後、ファイル '{$file}' がS3に存在しないことを確認しました（HTTP 404）。" . PHP_EOL;
}
```

- バケットが存在しない場合はバケットを作成して、ファイルをアップロードするスクリプト
- `--delete`を付けるとアップロードしたファイルを消します

## 確認

`docker compose up`で起動後に`s3.php`を動かしてみます。

```sh
php s3.php
Bucket 'local-test' 存在しない。作成中...
Bucket 'local-test' 作成完了。
ファイルのURL => http://127.0.0.1:4566/local-test/hello.txt
ファイルの内容 => hello world!!
```

`s3.php`を動かすと初回の実行ではバケットの作成、ファイルアップロードの順番に動いています。

```sh
php s3.php
Bucket 'local-test' 存在する。
ファイルのURL => http://127.0.0.1:4566/local-test/hello.txt
ファイルの内容 => hello world!!
```

2回目はすでに作成済みなので、先程作成したバケットを利用している。

次にアップロードしたファイルを削除してみる。

```sh
php s3.php --delete
Bucket 'local-test' 存在する。
ファイルのURL => http://127.0.0.1:4566/local-test/hello.txt
ファイルの内容 => hello world!!
削除後、ファイル 'hello.txt' がS3に存在しないことを確認しました（HTTP 404）。
```

削除後、ファイル確認が入っているので存在しなければ404になる。
確認は何度か行い、上限に達すると例外が発生し、ログは出ないようになっている。
（今回はそこまで確認していない。）

## まとめ

簡単ではあるけど、Flociを使ってS3のファイル操作を行ってみました。

今回は永続化の設定は行っていないため、Flociのコンテナを停止するとアップロードしたファイルは消えてしまいますが、
ローカル環境でS3の動作確認を行うには十分かなって思います。

もし、永続化が必要あれば、compose.yamlに以下の設定を追加すれば可能です。

```yaml
environment:
  FLOCI_STORAGE_SERVICES_S3_MODE: persistent
  FLOCI_STORAGE_PERSISTENT_PATH: /app/data
volumes:
  - ./data:/app/data
```

最後に今回使ったコードは以下にあります。
https://github.com/naopusyu/php-floci-s3
