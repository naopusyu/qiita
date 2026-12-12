---
title: Laravelでクエリとトランザクションの実行時間を監視する
tags:
  - PHP
  - Laravel
private: false
updated_at: '2026-12-12T21:03:49+09:00'
id: a86d1e8ae6fb2e957e65
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Laravelには`DB::whenQueryingForLongerThan()`と`DB::whenTransactionRunsLongerThan()`というメソッドが用意されています。

これらのメソッドを使うことで、クエリの累積実行時間やトランザクションの継続時間が指定した時間を超えた際に、コールバックを実行することができます。

今回は、この2つの使い方を調べてみます。

## 環境

- PHP 8.6.0
- Laravel 13.46.0

## whenQueryingForLongerThan()

クエリの累積実行時間が指定した時間を超えた場合に、コールバックを実行するメソッドです。

Laravel 9.18.0で追加されました。

### 使い方

任意の場所に以下のコードを記述します。
第1引数には閾値をミリ秒単位で、第2引数にはコールバックを指定します。

https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Database/Connection.php#L939-L963

サンプルコードでは、1000ミリ秒（1秒）を超えた場合に、コネクション名・累積実行時間・SQLを出力するようにしています。

```php
use Illuminate\Database\Connection;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;

DB::whenQueryingForLongerThan(
    1000,
    function (Connection $connection, QueryExecuted $event) {
        var_dump([
            'connection' => $connection->getName(),            // コネクション
            'total_time' => $connection->totalQueryDuration(), // 閾値を超えた時の累積実行時間
            'sql' => $event->sql,                              // 閾値を超えた時に実行されたSQL
        ]);
    },
);
```

### 動作確認

データベースはSQLiteを使います。
SQLiteにはMySQLの`SLEEP()`に相当する組み込み関数がないため、独自に定義します。

https://www.php.net/manual/ja/pdo-sqlite.createfunction.php

```php
DB::connection()->getPdo()->createFunction(
    'sleep',
    function (float $seconds): int {
        usleep((int) ($seconds * 1_000_000));

        return 0;
    },
    1,
);
```

今回は以下のクエリを実行します。

```php
DB::select('SELECT sleep(0.2)');
DB::select('SELECT sleep(0.4)');
DB::select('SELECT sleep(0.6)'); // このクエリでコールバックが実行される想定です
DB::select('SELECT sleep(0.8)');
```

実行結果は次の通りです。

```
array(3) {
  ["connection"]=>
  string(6) "sqlite"
  ["total_time"]=>
  float(1215.24)
  ["sql"]=>
  string(17) "SELECT sleep(0.6)"
}
```

想定どおり、3回目のクエリで累積実行時間が1000ミリ秒（1秒）を超え、コールバックが実行されました。
4回目のクエリでも累積実行時間は閾値を超えていますが、コールバックは再実行されませんでした。

### 注意点

- 個々のクエリの実行時間ではなく累積実行時間が対象
- 累積実行時間はコネクション単位で管理される
- 閾値を超えた場合にコールバックが実行される
- コールバックは登録ごとに原則1回だけ実行される
- クエリを強制終了する機能ではない
- クエリ実行外のPHPの処理時間は含まれない

### 補足

コールバックは一度実行されると、そのままでは再実行されません。
累積実行時間をリセットし、コールバックを再実行できるようにするには、次の2つのメソッドを使います。

```php
// 累積実行時間をリセットする
DB::resetTotalQueryDuration();

// コールバックを再実行できる状態にする
DB::allowQueryDurationHandlersToRunAgain();
```

https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Database/Connection.php#L992-L995

https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Database/Connection.php#L970-L975

両方呼び出すことで、累積実行時間を**0**に戻し、再度閾値を超えた際にコールバックを実行できるようになります。

## whenTransactionRunsLongerThan()

トランザクションの継続時間が指定した時間を超えた場合に、コールバックを実行するメソッドです。

Laravel 13.44.0で追加されました。

### 使い方

任意の場所に以下のコードを記述します。
こちらも第1引数には閾値をミリ秒単位で、第2引数にはコールバックを指定します。

https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Database/Connection.php#L1004-L1035

サンプルコードでは、1000ミリ秒（1秒）を超えた場合に、コネクション名・イベント・継続時間を出力します。

コールバックの第2引数に渡されるイベントは、コミット時は`TransactionCommitted`、ロールバック時は`TransactionRolledBack`です。

```php
use Illuminate\Database\Connection;
use Illuminate\Database\Events\TransactionCommitted;
use Illuminate\Database\Events\TransactionRolledBack;
use Illuminate\Support\Facades\DB;

DB::whenTransactionRunsLongerThan(
    1000,
    function (
        Connection $connection,
        TransactionCommitted|TransactionRolledBack $event,
        float $duration
    ) {
        var_dump([
            'connection' => $connection->getName(), // コネクション
            'event' => $event::class,               // イベント
            'duration' => $duration,                // トランザクションの継続時間
        ]);
    },
);
```

### 動作確認

トランザクション内でPHPの`sleep()`を実行します。

```php
DB::transaction(function () {
    sleep(2);
});
```

クエリを実行せず、トランザクションの継続時間が1000ミリ秒（1秒）を超えるため、コールバックが実行される想定です。

実行結果は次の通りです。

```
array(3) {
  ["connection"]=>
  string(6) "sqlite"
  ["event"]=>
  string(47) "Illuminate\Database\Events\TransactionCommitted"
  ["duration"]=>
  float(2007.55)
}
```

想定どおり、1000ミリ秒（1秒）を超えたので、コールバックが実行されました。

### 注意点

- トランザクション内で実行したPHPの処理や外部APIのリクエストなども計測対象
- コールバックは閾値を超えた瞬間ではなく、トランザクションの終了時（コミットまたはロールバック時）に継続時間が閾値を超えている場合に実行される
- トランザクションを強制終了する機能ではない

## 2つのメソッドの違い

| 比較項目 | `whenQueryingForLongerThan()` | `whenTransactionRunsLongerThan()` |
|:-|:-|:-|
| 計測対象 | クエリの累積実行時間 | トランザクションの継続時間 |
| 計測単位 | コネクション | トランザクション |
| クエリの実行時間 | 含む | 含む※ |
| クエリ実行以外のPHPの処理時間 | 含まない | 含む※ |
| コールバックの実行 | クエリ実行後 | トランザクション終了時 |
| 強制終了 | しない | しない |

※ トランザクション内で実行した場合です。

## まとめ

今回2つのメソッドを調べてみました。

実行時間の長いクエリやトランザクションは、パフォーマンスのボトルネックになり得ます。今回紹介したメソッドは、こうした処理の検知に活用できそうです。

また、どちらも強制終了するような機能ではないので、監視の仕組みとして導入しやすそうです。
