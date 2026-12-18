---
title: PHPの戻り値型に false・true・null を指定できるのはいつから？
tags:
  - PHP
private: false
updated_at: '2026-12-18T22:28:14+09:00'
id: 54b6a94afd1a7439bdfb
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

PHP 8.0からUnion Typesが導入され、型宣言に複数の型を指定できるようになりました。

何気なく、`string|false`といった型指定を書いた時に、ふと疑問が生まれました。

あれ？`false`って単独で指定できたのはどのバージョンだっけ？
`true`や`null`はどうだったかな？

せっかくなので、PHPのバージョンごとに実際にコードを実行して確認してみることにします。

## 検証用コード

今回、7パターンの型指定のコードを用意しました。

- `string|false`
- `string|null`
- `false`
- `null`
- `true`
- `string|true`
- `true|false`

<details><summary>コードは長いので折りたたみです。</summary>

```php:1.php
<?php

function example(): string|false
{
    return false;
}

var_dump(example());
```

```php:2.php
<?php

function example(): string|null
{
    return null;
}

var_dump(example());
```

```php:3.php
<?php

function example(): false
{
    return false;
}

var_dump(example());
```

```php:4.php
<?php

function example(): null
{
    return null;
}

var_dump(example());
```

```php:5.php
<?php

function example(): true
{
    return true;
}

var_dump(example());
```

```php:6.php
<?php

function example(): string|true
{
    return true;
}

var_dump(example());
```

```php:7.php
<?php

function example(): true|false
{
    return true;
}

var_dump(example());
```


</details>

## 環境

実行する環境は以下の通りです。
- Union Typesの導入前のPHP 7.4からPHP 8.6までとする
- 各バージョンの環境はDocker Imageを使います

## 実行

以下のコマンドで一括で実行します。

※ 普段fishを使っているため、fishの構文で記載しています。

```sh
for php_version in 7.4 8.0 8.1 8.2 8.3 8.4 8.5 8.6
    echo "========== PHP $php_version =========="

    docker run --rm -v "$PWD:/app" -w /app php:$php_version-cli \
        sh -c 'for file in *.php; do echo "=== $file ==="; php "$file"; echo; done'
end
```

その結果はこちらです。

<details><summary>結果も長いので折りたたみです。</summary>

```sh
========== PHP 7.4 ==========
=== 1.php ===

Parse error: syntax error, unexpected '|', expecting '{' in /app/1.php on line 3

=== 2.php ===

Parse error: syntax error, unexpected '|', expecting '{' in /app/2.php on line 3

=== 3.php ===

Fatal error: Cannot use 'false' as class name as it is reserved in /app/3.php on line 3

=== 4.php ===

Fatal error: Cannot use 'null' as class name as it is reserved in /app/4.php on line 3

=== 5.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/5.php on line 3

=== 6.php ===

Parse error: syntax error, unexpected '|', expecting '{' in /app/6.php on line 3

=== 7.php ===

Parse error: syntax error, unexpected '|', expecting '{' in /app/7.php on line 3

========== PHP 8.0 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===

Fatal error: False can not be used as a standalone type in /app/3.php on line 3

=== 4.php ===

Fatal error: Null can not be used as a standalone type in /app/4.php on line 3

=== 5.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/5.php on line 3

=== 6.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/6.php on line 3

=== 7.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/7.php on line 3

========== PHP 8.1 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===

Fatal error: False can not be used as a standalone type in /app/3.php on line 3

=== 4.php ===

Fatal error: Null can not be used as a standalone type in /app/4.php on line 3

=== 5.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/5.php on line 3

=== 6.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/6.php on line 3

=== 7.php ===

Fatal error: Cannot use 'true' as class name as it is reserved in /app/7.php on line 3

========== PHP 8.2 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===
bool(false)

=== 4.php ===
NULL

=== 5.php ===
bool(true)

=== 6.php ===
bool(true)

=== 7.php ===

Fatal error: Type contains both true and false, bool should be used instead in /app/7.php on line 3

========== PHP 8.3 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===
bool(false)

=== 4.php ===
NULL

=== 5.php ===
bool(true)

=== 6.php ===
bool(true)

=== 7.php ===

Fatal error: Type contains both true and false, bool should be used instead in /app/7.php on line 3

========== PHP 8.4 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===
bool(false)

=== 4.php ===
NULL

=== 5.php ===
bool(true)

=== 6.php ===
bool(true)

=== 7.php ===

Fatal error: Type contains both true and false, bool must be used instead in /app/7.php on line 3

========== PHP 8.5 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===
bool(false)

=== 4.php ===
NULL

=== 5.php ===
bool(true)

=== 6.php ===
bool(true)

=== 7.php ===

Fatal error: Type contains both true and false, bool must be used instead in /app/7.php on line 3
Stack trace:
#0 {main}

========== PHP 8.6 ==========
=== 1.php ===
bool(false)

=== 2.php ===
NULL

=== 3.php ===
bool(false)

=== 4.php ===
NULL

=== 5.php ===
bool(true)

=== 6.php ===
bool(true)

=== 7.php ===

Fatal error: Type contains both true and false, bool must be used instead in /app/7.php on line 3
Stack trace:
#0 {main}
```

</details>


## まとめ

実行結果からわかったことは次の通りです。

- PHP 7.4は全てエラー
- PHP 8.0からUnion Typesの一部として`false`と`null`が指定可能になった
- PHP 8.1では変化はなかった
- PHP 8.2から`false`と`null`が単独で指定可能になった
- PHP 8.2から`true`型が導入された
- PHP 8.3からPHP 8.6までは変化なし
- `true|false`はPHP 8.6でも許可はされていない

最後に一覧にするとこのような形です。

| 型指定 | PHP 7.4 | PHP 8.0 | PHP 8.1 | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 | PHP 8.6 |
|:-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `string\|false` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `string\|null`  | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `false`         | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `null`          | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `true`          | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `string\|true`  | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `true\|false` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
