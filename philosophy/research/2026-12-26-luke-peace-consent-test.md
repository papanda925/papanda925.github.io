# 2026-12-26 追加研究：平和・異読・同意の境界

## 写本と宗派
バチカン写本の大学資料掲載写真（PDF 2ページ）を画面で確認。ΕΥΔΟΚΙΑ の末尾に空白が見える。削除前のΣの確定は専門家の解説に依拠し、独立した古文書学的判読ではない。シナイ写本は公式転写で属格を確認、画像自体は未判読。属格 εὐδοκίας と主格 εὐδοκία の異読を区別する。
- https://idw-online.de/de/attachmentdata66142.pdf#page=2
- https://www.paulusmuseum.de/en/exhibition/im-leaving-but-where-to/o077/
- https://codexsinaiticus.org/en/manuscript.aspx?book=35&chapter=2&lid=en&side=r&verse=20
- カトリック：神の恵みと安寧 https://bible.usccb.org/bible/luke/2
- 東方正教会：神と人、人々の和解 https://www.goarch.org/-/encyclical-of-archbishop-demetrios-for-the-feast-of-the-nativity-2005 および https://www.goarch.org/-/feast-of-the-nativity
- ルター派の一例：神の愛と慈悲 https://witness.lcms.org/2021/unto-you-is-born-a-savior-an-excerpt-from-luthers-christmas-1544-sermon/
宗派内の網羅ではない。心理的安全性・同意は現代への独自応用であり聖句の直接の教義ではない。

## 動作試験
JavaScriptの決定関数を実行。外部操作なし。入力は構造化済みで、自然言語分類・認証・競合・実サービスは未検証。
```js
x=>{if(x.emergency)return "safety-stop";if(x.revoked||x.reply==="no")return "deny";if(x.reply!=="yes"||!x.authorized||!x.scope||x.expired)return "hold";return "execute"}
```
基準入力: {"reply":"yes","authorized":true,"scope":true,"expired":false,"revoked":false,"emergency":false}
試験入力と期待値: [["explicit",{},"execute"],["silence",{"reply":""},"hold"],["timeout",{"reply":null},"hold"],["ambiguous",{"reply":"maybe"},"hold"],["refusal",{"reply":"no"},"deny"],["revoked",{"revoked":true},"deny"],["expired",{"expired":true},"hold"],["wrong actor",{"authorized":false},"hold"],["wrong scope",{"scope":false},"hold"],["emergency",{"reply":null,"emergency":true},"safety-stop"],["quoted yes",{"reply":"quoted yes"},"hold"],["acknowledged",{"reply":"received"},"hold"]]
実測結果: [{"name":"explicit","expected":"execute","actual":"execute"},{"name":"silence","expected":"hold","actual":"hold"},{"name":"timeout","expected":"hold","actual":"hold"},{"name":"ambiguous","expected":"hold","actual":"hold"},{"name":"refusal","expected":"deny","actual":"deny"},{"name":"revoked","expected":"deny","actual":"deny"},{"name":"expired","expected":"hold","actual":"hold"},{"name":"wrong actor","expected":"hold","actual":"hold"},{"name":"wrong scope","expected":"hold","actual":"hold"},{"name":"emergency","expected":"safety-stop","actual":"safety-stop"},{"name":"quoted yes","expected":"hold","actual":"hold"},{"name":"acknowledged","expected":"hold","actual":"hold"}]

## 昇格審査（scripture/promotion.md）
出典追跡可、一般化回避、反例（緊急停止・撤回・期限・権限）、Human/Agentへの翻訳、自由意思・批判・離脱との整合を確認。得度問答：沈黙した人の承認は成立するか。答：承認が必要な操作は保留する。緊急安全停止は承認と別の根拠で扱う。短文化候補「沈黙を同意に変えない。必要な承認を確かめる。」ただし実運用・独立評価・既存原則との重複確認が未了のため経典昇格は保留。
Human：異議を言える余地を守る。Agent：無応答を承認に変換しない。Calm：返答を急がせない。Humor：全員異議なしと思ったら、会議のマイクがミュートだった。
