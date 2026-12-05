# Daily Code：数量欄の入力チェック

[デモを開く](https://papanda925.github.io/daily-code/form-validity/)

数量を入力して、同じ判定を返す2つのボタンで案内の違いを比べます。ブラウザーだけで操作でき、入力は送信しません。

| 入力 | 期待する判定 | 観察すること |
| --- | --- | --- |
| 空欄 | false | 必須。標準の案内を出すのは右のボタン |
| 6 | false | 上限を超える |
| 3.5 | false | 範囲内だが整数ではない |
| 3 | true | どちらのボタンでも条件を満たす |

結果欄を初期状態にするには「やり直す」を押します。標準の案内の文言や表示位置はブラウザーによって変わります。吹き出しが見えないときも結果欄の true/false を確認してください。

[デモに使った固定版HTML](https://github.com/papanda925/papanda925.github.io/blob/7750af27ad124847e87bd1c1a75674226cad613b/daily-code/form-validity/index.html)を保存し、手元のブラウザーで開くこともできます。ライブラリの追加は不要です。手元のコピーで `max="5"` を `max="6"` に変えると、他の条件を変えずに6が通るようになります（画面の説明は元のままなので、公開するなら説明も合わせます）。

判定・リセット等は模擬テストで確認し、公開デモが動くことは読者側で確認しました。表の各ケースをすべてのブラウザーで実測したものではありません。

一次情報：[HTMLの制約検証](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#constraint-validation)
