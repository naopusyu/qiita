---
title: Webページにチョコミントを降らせるChrome拡張を作った
tags:
  - JavaScript
  - Chrome
  - Chrome拡張
  - canvas
  - 個人開発
private: false
updated_at: '2026-12-25T07:08:01+09:00'
id: 387d1f5592f7b46f5503
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

今日は12/25、クリスマスです。
そんな日にWebページに雪を降らせてみようと思いましたが、
それだと普通なので、雪の代わりに🍫チョコミント🌿を降らせるChrome拡張を作ってみました。

https://github.com/naopusyu/choco-mint-rain

## チョコミントを降らせる

早速ですが、降らせます！

![Webページにチョコミントが降る様子](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2288159/91ad2308-55d3-4cfa-84cc-12c0e8965858.gif)

:::note info
チョコミントが降っている間も、Webページはいつもどおり操作できます。
:::

ここからは、このChrome拡張の**こだわり**を紹介します。

### Webページの操作を妨げない

Canvasを画面全体に重ねると、そのままではCanvasがクリックを受け取ってしまいます。
`pointer-events: none`を指定することで、チョコミントが降っている間もWebページを操作できるようにしています。

### Webページの手前に表示する

Webページのコンテンツよりも手前にチョコミントを表示するため、`z-index`に大きな値を指定しています。

ただし、ページによっては、チョコミントがコンテンツの手前に表示されないこともあります。

### アニメーション終了後に元に戻す

最後の粒が画面の下に落ちたら、追加したCanvasを削除します。
これにより、アニメーション終了後は元のWebページに戻るので、後片付けも完璧です。

```js
if (particles.length > 0) {
    requestAnimationFrame(animate);
} else {
    // アニメーション終了後にCanvasを削除
    canvas.remove();
}
```

## まとめ

クリスマスに、雪の代わりにチョコミントを降らせるChrome拡張を作ってみました。

動画では伝わりにくいですが、実は拡張機能メニューにあるアイコンを連打すると、チョコミントの土砂降りになります。

ぜひ試してみてください！
