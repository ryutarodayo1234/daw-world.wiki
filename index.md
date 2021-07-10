## ResponsivDesign
[2021年 レスポンシブデザインのブレイクポイントまとめ！](https://daib-log.com/responsive/)
> SP基準でコーディングする場合
> * スマートフォン：設定なし（実質599px以下）
> * タブレット：600px`min-width : 600px`
> * PC：1,025px`min-width : 1025px`

## svg
[SVG - OpenSquereJP](https://design.kyusan-u.ac.jp/OpenSquareJP/?SVG)

> **SVGタグによる配置**

`<svg width="100" height="100">
   <circle cx="50" cy="50" r="40" stroke="black" stroke-width="10" fill="red" />
</svg>`

> SVG形式の図形を、以下のように直接記述<br />
直接タグで記述することで、CSS のマウスホバーや、JavaScriptによる直接操作が可能になります。<br />
SVGを作成できるツールがある場合は、まずそれを使って図形を描画し、.svg形式で保存します。.svg はテキストファイルなので、これをテキストエディタで開くとソースコードが見えます。<svg> 〜 </svg> の部分（実質全部）をそのままHTMLにコピー&ペーストで表示できます。

### アニメーション用jsプラグイン
* [vivus.js](http://maxwellito.github.io/vivus/)
    * [GitHub](https://github.com/maxwellito/vivus)←解説
    * [Vivus Instant](https://maxwellito.github.io/vivus-instant/)
        * [Vivus.jsで絵描き風のSVGアニメーションをする](https://www.evoworx.co.jp/blog/animating-svg-with-vivus-js/)

### Parallax
* [parallax.js](http://pixelcog.github.io/parallax.js/)
    * [OpenSquareJP - Parallax](https://design.kyusan-u.ac.jp/OpenSquareJP/?jQuery/Parallax)←[parallax.js](http://pixelcog.github.io/parallax.js/)の解説