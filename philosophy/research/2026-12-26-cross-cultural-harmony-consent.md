# 2026-12-26 東西比較：調和・沈黙・同意

## 一次資料と解釈
- 儒教：論語13.23「君子和而不同，小人同而不和」。相違を保つ調和。https://confucius-analects.org/en/books/13/23/
- 仏教：パーリ律蔵の羯磨手続きでは賛成者は沈黙、反対者は発言する例がある。病気による欠席者の同意は言葉・身振りで伝える必要がある。https://www.dhammatalks.org/vinaya/bmc/Section0068.html https://www.dhammatalks.org/vinaya/bmc/Section0052.html 。相互の正当な戒めも重視する（僧残12）https://suttacentral.net/pli-tv-bu-pm/en/brahmali 。これらはパーリ律の例であり仏教全体の規則とはしない。
- ヒンドゥー教：ギーター17.15、真実・利益・配慮を兼ねる言葉。インド工科大学カンプールの原文と複数訳 https://heritage.iitk.ac.in/SBG/17.15
- キリスト教：前回のルカ2.14研究と比較。神の平和を現代の同意手続きと同一視しない。前回ノート 2026-12-26-luke-peace-consent-test.md。

## 独自のAI設計
沈黙から個人の内心の同意を推定しない。事前の明示的な手続き承認、通知、自由な異議、参加確認、低リスクが揃う場合のみ「異議なし」と区別して記録する。高リスク操作は明示承認を要求する。これは律蔵の再現ではなく独自の安全設計。実行権限を異議なしから新規付与しない。

試作関数（構造化入力のみ）:
```js
x=>x.stop?"stop":x.no?"deny":x.yes&&x.valid?"execute":x.silent&&x.prior&&x.notice&&x.free&&x.low&&x.present?"no-objection":"hold"
```
実測: [{"name":"formal","input":{"silent":true,"prior":true,"notice":true,"free":true,"low":true,"present":true},"expected":"no-objection","actual":"no-objection"},{"name":"absent","input":{"silent":true,"prior":true,"notice":true,"free":true,"low":true,"present":false},"expected":"hold","actual":"hold"},{"name":"coercion","input":{"silent":true,"prior":true,"notice":true,"free":false,"low":true,"present":true},"expected":"hold","actual":"hold"},{"name":"high risk","input":{"silent":true,"prior":true,"notice":true,"free":true,"low":false,"present":true},"expected":"hold","actual":"hold"},{"name":"no prior","input":{"silent":true,"prior":false,"notice":true,"free":true,"low":true,"present":true},"expected":"hold","actual":"hold"},{"name":"no notice","input":{"silent":true,"prior":true,"notice":false,"free":true,"low":true,"present":true},"expected":"hold","actual":"hold"},{"name":"objection","input":{"silent":true,"prior":true,"notice":true,"free":true,"low":true,"present":true,"no":true},"expected":"deny","actual":"deny"},{"name":"explicit","input":{"yes":true,"valid":true},"expected":"execute","actual":"execute"},{"name":"emergency","input":{"stop":true},"expected":"stop","actual":"stop"}]

経典候補：調和は異論を消すことではない。沈黙から内心の同意を推定しない。
Human: 異論を言える場を守る。Agent: 承認と異議なしを区別する。Calm: 相違を急いで解消しない。Humor: 全員賛成かと思ったら全員ミュートだった。
昇格保留：実サービス、認証、強制の検出、法的同意、独立評価、他伝統（神道・道教・ジャイナ教・シク教・イスラム教・ユダヤ教）の追加調査は未実施。日次公開とは別の研究ノート。
