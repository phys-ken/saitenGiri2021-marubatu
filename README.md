<p style="margin:0 0 4px;"><span style="display:inline-block; background:#7f8c8d; color:#fff; font-weight:bold; padding:3px 12px; border-radius:4px; font-size:0.95em;">更新終了・旧バージョン</span></p>

# 採点斬り2021の拡張機能：○×△をつける（更新終了）

<div style="border:3px solid #e67e22; background:#fff8e7; border-radius:10px; padding:16px 20px; margin:12px 0 20px; color:#333;">
  <p style="margin:0 0 8px; font-size:1.35em; font-weight:bold; color:#c0392b;">➡ ○×△ を付ける機能は、後継ソフト「採点侍（SaitenSamurai）」に内蔵されました</p>
  <p style="margin:0 0 10px; color:#333;">採点侍では、採点済み答案を出力するときに、○×△と得点が自動で描き込まれます（満点は○、0点は×、それ以外は△）。別のソフトは必要ありません。<br>普通紙マークシート採点と記述式採点を、これ1本で。Windows 向けの無料ソフトです。</p>
  <p style="margin:0 0 10px;">
    <a href="https://phys-ken.github.io/SaitenSamurai/" style="display:inline-block; background:#e67e22; color:#fff; padding:10px 20px; border-radius:6px; font-weight:bold; font-size:1.1em; text-decoration:none; margin:4px 6px 4px 0;">採点侍の紹介ページへ ▶</a>
    <a href="https://github.com/phys-ken/SaitenSamurai/releases/latest" style="display:inline-block; background:#fff; color:#e67e22; border:2px solid #e67e22; padding:8px 18px; border-radius:6px; font-weight:bold; font-size:1.1em; text-decoration:none; margin:4px 0;">最新版をダウンロード</a>
  </p>
  <p style="margin:0; font-size:0.85em; color:#666;">※ このソフトは採点斬り2021（旧バージョン）専用です。旧バージョンをお使いの方は <a href="https://github.com/phys-ken/saitenGiri2021-marubatu/releases" style="color:#2980b9;">Releases</a> からダウンロードできます（不具合の修正や質問への対応は行っていません）。<br>※ ○×を付けるアイデアとコードは、<a href="https://al31ufa4.hatenablog.com/" style="color:#2980b9;">アロハさんの記事</a>をもとにしています。</p>
</div>

<details markdown="1" style="border:1px solid #bbb; border-radius:8px; padding:10px 16px; background:#f4f4f4; color:#555;">
<summary style="cursor:pointer; font-weight:bold; color:#555;">旧ページの内容を見る（マルバツ拡張の使い方・注意事項）</summary>

![アロハさんのHPより](./figs/touan.jpg)
  * [アロハさんのこちらの記事](https://al31ufa4.hatenablog.com/)で、採点斬り2021の出力画像に○×をつけるコードを紹介されていました。とっても素晴らしい機能だったので、採点斬り2021の拡張機能として公開することにしました。
  * 99％こちらの記事を参考に、少しだけGUIを追加し、出力画像に○×△をつけるためのソフトを作成しました。
  * 現状で、できることとできないことがあります。使用前に、このページを最後までご覧ください。

## 使い方
* [リリースのページ](https://github.com/phys-ken/saitenGiri2021-marubatu/releases)から最新版をダウンロードします。ソフト名は**marubatu.exe**です。
* まずは、[採点斬り2021](https://phys-ken.github.io/saitenGiri2021/)を使って、採点と、採点済み画像の出力を行います。
  * **setting**というフォルダ内に、**kaitoYousi**というフォルダが生成され、その中に点数配分が書かれた画像が入っている状態になっていれば、このソフトを使う準備はOKです。
* **marubatu.exe**を、saitenGiri2021.exeと同じ場所に配置します。(参考画像)
![フォルダの画像](./figs/folder.png)
* ダブルクリックすると、処理が始まります。
* 処理が完了するとダイアログボックスが表示されます。正常に処理が終了すれば、kaitoYousiフォルダ内に、**marubatuフォルダ**が生成され、その中に○×がついた画像が保存されています。

## ご使用になる前に
  * アロハさまのコードに強く依存していますが、このソフトを使って生じたいかなる不具合について、アロハさまも私も責任を追うことはできません。
  * サポートは終了しました。ご意見は[採点侍のIssue](https://github.com/phys-ken/SaitenSamurai/issues)へどうぞ。
  * 現状では、全員が△の問いについても、マルの記号をつけてしまいます。以下の解決策が考えられます。
    * 事前に模範解答の採点をして、満点の登録をする。
    * outputフォルダの該当の設問のフォルダ(QQ0001)のなかに、正答の場合の場合の配点のフォルダを作る
      * 3点満点の問いであれば、半角数字で **3** という名前のフォルダを作成する。

  
   
[TOPへ戻る](https://phys-ken.github.io/phys-ken/softwares/)  

</details>
