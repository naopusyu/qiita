---
title: C#でチョコミント色のQRコードを生成するツールを作った
tags:
  - C#
  - .NET
  - QRcode
  - CLI
  - 個人開発
private: false
updated_at: '2026-12-24T07:07:23+09:00'
id: bcb9bda7f64a03eeb78f
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

QRコードをただ出力するだけでは味気なかったので、URLを渡すと🍫チョコミント🌿色のQRコードを生成するCLIを作りました。

https://github.com/naopusyu/choco-mint-qrcode

## ツールの推しポイント

### C#で作った

新しい言語に挑戦してみたくて、今回はC#でCLIツールを作りました。
URLからQRコードを生成してPNGにするところには、`QRCoder`を使っています。

https://github.com/Shane32/QRCoder

### `.cs` ファイル1つで動く

C#のファイルベースアプリにしたので、`.csproj`を用意せずに`dotnet run`で実行できるのがいいですね。

https://learn.microsoft.com/ja-jp/dotnet/core/sdk/file-based-apps

### チョコ色とミント色

最後はチョコミントの色です。
QRコードのマスはチョコレート色（`#573A2D`）、背景はミント色（`#98DFC3`）にしています。

## 実行してみる

では、個人サイトの`https://choco-mint.garden/` をQRコードにしてみます。

引数にQRコードにしたいURLと、画像の目安サイズをピクセル単位で指定します。サイズは省略でき、省略時の目安は500pxです。

.NET 10 SDK以降を用意し、リポジトリのルートで次のコマンドを実行します。

```sh
dotnet run choco-mint-qrcode.cs -- "https://choco-mint.garden/" 300
```

```text
🍫 Choco Mint QR Code Generator 🌿
----------------------------------------
[INFO] Generating QR code...
  URL         : https://choco-mint.garden/
  ECC Level   : Q
  Modules     : 37
  Module Size : 8px
  Target Size : 300px
  Image Size  : 296 x 296px
  Chocolate   : #573A2D
  Mint        : #98DFC3
[INFO] Rendering PNG image...
[INFO] Saving choco-mint.png...
----------------------------------------
[SUCCESS] QR code generated!
  Output    : choco-mint.png
  File Size : 416 bytes
```

生成された `choco-mint.png` がこちらです。

![チョコミント色のQRコード](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2288159/b4a41d4d-e06e-4ddb-b268-bb42b5c91fe7.png "チョコミント色のQRコード")

## まとめ

今回はC#で、推しのチョコミント色のQRコードを生成するCLIを作りました。
ファイルベースアプリなら、`.cs`ファイル1つで書いてすぐに試せるので、今回のような小さなツールを作るのにちょうどよかったです。
