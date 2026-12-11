---
title: Composer 2.11で追加されたauditコマンドの--directオプションを使ってみる
tags:
  - PHP
  - Composer
private: false
updated_at: '2026-12-11T23:16:52+09:00'
id: 004e4cfc39091a4722cb
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Composer 2.11では、`composer audit` に `--direct`（`-D`）オプションが追加されました。

https://blog.packagist.com/composer-2-11-release/

今回は、`--direct` の有無でチェック結果がどう変わるか試してみます。

## 環境

- PHP 8.6.0
- Composer 2.11.4

## --directオプションとは

ドキュメントを読むと次のように書かれています。

https://getcomposer.org/doc/03-cli.md#audit

> --direct (-D): Only audit packages directly required by the root package, skipping transitive dependencies.

`--direct` を付けると、プロジェクトの `composer.json` の `require` や `require-dev` に記載した直接依存のパッケージだけをチェックします。
それらのパッケージがさらに必要とする間接依存のパッケージは、チェック対象から外れます。

## 使い方

実際に使ってみます。

`composer audit`コマンドのオプションですから以下の指定で実行できます。

```sh
composer audit --direct
```

短縮形でも実行できます。

```sh
composer audit -D
```

## 検証条件

`--direct` の有無でチェック結果を比較するため、脆弱性情報が報告されているバージョンのパッケージを使います。

- 直接依存 `laravel/framework` 13.45.0
- 間接依存 `league/commonmark` 2.10.0

プロジェクトの `composer.json` の `require` には `laravel/framework` だけを記載しています。

```json
{
    "require": {
        "laravel/framework": "13.45.0"
    }
}
```

## 実行

まずは`--direct`オプションなしで実行します。

※ 長いので折りたたみです。

<details><summary>オプションなし</summary>

```sh
composer audit
Found 10 security vulnerability advisories affecting 2 packages:
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-t3j2-z489-s8s7                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Operator injection in the two-argument form of whereRelation(), wherePivot() and |
|                   | whereNot()                                                                       |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-4829-mfp9-g3rr     |
| Affected versions | >=13.0.0,<13.46.0|<12.77.0                                                       |
| Reported at       | 2026-12-09T09:22:01+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-3hwq-8887-7jyg                                                              |
| CVE               | NO CVE                                                                           |
| Title             | TrustProxies accepts non-path X-Forwarded-Prefix values, allowing generated URLs |
|                   | and password reset links to point to another host                                |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-mgcq-m6gm-6rf9     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-5dj2-fd25-jhbd                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Memory exhaustion in validation message formatting via placeholders in wildcard  |
|                   | array keys                                                                       |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-95r9-r7qm-3h5q     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-wc5q-4dzj-9kcd                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Unvalidated X-Forwarded-Prefix from trusted proxies allows URL injection into    |
|                   | generated URLs and password-reset mail                                           |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-584h-q53v-xhgf     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-xdzw-wz88-g4fr                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Unescaped Vite asset tag attributes with trusted X-Forwarded-Prefix allow HTML   |
|                   | injection in framework                                                           |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-ghf7-h74p-xxrm     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-h3t8-9js4-fnmt                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Open redirect bypass in RedirectResponse::enforceSameOrigin() via backslash URL  |
|                   | parser mismatch                                                                  |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-fm9p-5jp3-v552     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | league/commonmark                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-2bmm-q557-5vc9                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Inefficient regular expressions allow denial of service, especially with PCRE    |
|                   | JIT disabled                                                                     |
| URL               | https://github.com/thephpleague/commonmark/security/advisories/GHSA-jj45-w5cj-2h |
|                   | c8                                                                               |
| Affected versions | <=2.10.8                                                                         |
| Reported at       | 2026-11-25T20:11:52+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | league/commonmark                                                                |
| Severity          | low                                                                              |
| Advisory ID       | PKSA-m1cp-gj4q-vmzp                                                              |
| CVE               | NO CVE                                                                           |
| Title             | `max_delimiters_per_line` undercounted long delimiter runs                       |
| URL               | https://github.com/thephpleague/commonmark/security/advisories/GHSA-h4px-59g8-q3 |
|                   | 7c                                                                               |
| Affected versions | >=2.6.0,<2.10.8                                                                  |
| Reported at       | 2026-11-24T15:45:56+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | league/commonmark                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-r8hh-2rbv-9n38                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Excessive backtracking in AttributesExtension attribute list parsing             |
| URL               | https://github.com/thephpleague/commonmark/security/advisories/GHSA-8q9g-2c37-97 |
|                   | xp                                                                               |
| Affected versions | >=2.0.0,<2.10.8                                                                  |
| Reported at       | 2026-11-24T15:45:54+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | league/commonmark                                                                |
| Severity          | high                                                                             |
| Advisory ID       | PKSA-m4t9-vsgq-8khn                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Quadratic-time denial of service in the GitHub Flavored Markdown Table extension |
|                   | block-start scan                                                                 |
| URL               | https://github.com/thephpleague/commonmark/security/advisories/GHSA-3q6v-r5mr-hx |
|                   | v8                                                                               |
| Affected versions | >=2.0.0,<=2.10.1                                                                 |
| Reported at       | 2026-09-21T12:30:10+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
```

</details>

2つのパッケージで計10件の脆弱性情報が報告されました。内訳は、直接依存の `laravel/framework` が6件、間接依存の `league/commonmark` が4件です。

次に、`--direct` を付けて実行します。

<details><summary>オプションあり</summary>

```sh
composer audit --direct
Found 6 security vulnerability advisories affecting 1 package:
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-t3j2-z489-s8s7                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Operator injection in the two-argument form of whereRelation(), wherePivot() and |
|                   | whereNot()                                                                       |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-4829-mfp9-g3rr     |
| Affected versions | >=13.0.0,<13.46.0|<12.77.0                                                       |
| Reported at       | 2026-12-09T09:22:01+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-3hwq-8887-7jyg                                                              |
| CVE               | NO CVE                                                                           |
| Title             | TrustProxies accepts non-path X-Forwarded-Prefix values, allowing generated URLs |
|                   | and password reset links to point to another host                                |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-mgcq-m6gm-6rf9     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-5dj2-fd25-jhbd                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Memory exhaustion in validation message formatting via placeholders in wildcard  |
|                   | array keys                                                                       |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-95r9-r7qm-3h5q     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-wc5q-4dzj-9kcd                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Unvalidated X-Forwarded-Prefix from trusted proxies allows URL injection into    |
|                   | generated URLs and password-reset mail                                           |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-584h-q53v-xhgf     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-xdzw-wz88-g4fr                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Unescaped Vite asset tag attributes with trusted X-Forwarded-Prefix allow HTML   |
|                   | injection in framework                                                           |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-ghf7-h74p-xxrm     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | laravel/framework                                                                |
| Severity          | medium                                                                           |
| Advisory ID       | PKSA-h3t8-9js4-fnmt                                                              |
| CVE               | NO CVE                                                                           |
| Title             | Open redirect bypass in RedirectResponse::enforceSameOrigin() via backslash URL  |
|                   | parser mismatch                                                                  |
| URL               | https://github.com/laravel/framework/security/advisories/GHSA-fm9p-5jp3-v552     |
| Affected versions | <12.76.0|>=13.0.0,<13.46.0                                                       |
| Reported at       | 2026-12-09T00:00:00+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
```
</details>

`--direct` を付けると、間接依存の `league/commonmark` がチェック対象から外れ、直接依存の `laravel/framework` の6件だけが報告されました。

## まとめ

使ってみた感想としては、普段の脆弱性チェックには `composer audit` を使い、直接依存だけを確認したいときに `--direct` を付けるのがよさそうです。

このオプションを追加した Pull Request でも、同じようなコメントが書かれています。

https://github.com/composer/composer/pull/13121#issuecomment-6288272288
