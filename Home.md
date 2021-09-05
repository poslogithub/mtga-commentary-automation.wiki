Welcome to the mtga-commentary-automation wiki!

# MTGATrackerがWebSocketで送ってくるJSONメッセージ一覧

* data_type
  * decklist_change (無視する)
    * decks
  * error (無視する)
    * error
  * game_state (無視する)
    * draw_odds
  * message
    * authenticateResponse
    * decisionPlayerChange (無視する)
    * game_history_event
  * None
    * match_complete

## authenticateResponse

自分の[[screenName]]取得に使う（authenticateResponse.screenName）。

## game_history_event

配列。<br />
配列の要素数と、2番目の要素（文字列）が何かによって扱いを変える。<br />
どれにも引っかからなかったときにデバッグログを残すようにしたい。<br />

### 要素数:1

* 2番目の要素無し
  * { "text": "`N` / `screenName` Turn `M`", "type": "turn" }
    * `N`は自分と相手を合わせたターン数、<br />screenNameはアクティブプレイヤーの[[screenName]]、<br />`M`はアクティブプレイヤーのターン数

### 要素数:2

* ` draws`
  * { "text": `相手のscreenName`, "type": "opponent" }
  * " draws"
* ` resolves`
  * { "text": `カード名`, "type": `hero/opponent` }
  * " resolves"
* ` attacking`
  * { "text": `カード名`, "type": `hero/opponent` }
  * " attacking"

### 要素数:3

* ` vs `
  * { "text": `自分のscreenName`, "type": "hero" }
  * " vs "
  * { "text": `相手のscreenName`, "type": "opponent" }
* ` plays `
  * { "text": `screenName`, "type": `hero/opponent` }
  * " plays "
  * { "text": `カード名`, "type": `hero/opponent` }
* ` casts `
  * { "text": `screenName`, "type": `hero/opponent` }
  * " casts "
  * { "text": `カード名`, "type": `hero/opponent` }
* ` draws `
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }
* `'s life total changed `
  * { "text": `screenName`, "type": `hero/opponent` }
  * "'s life total changed "
  * "`N` -> `M`"
    * `N`は変更前のライフ総量、<br />`M`は変更前のライフ総量
* ` sent to graveyard `
  * { "text": `カード名`, "type": `hero/opponent` }
  * " sent to graveyard "
  * `理由`
    * "(Sacrifice)"
    * "(SBA_Damage)"
    * "(SBA_UnattachedAura)"
    * "(SBA_ZeroToughness)"
      * SBAは状況起因処理（State-Based Action）の略
* ` blocks `
  * { "text": `カード名`, "type": `hero/opponent` }
  * " blocks "
  * { "text": `カード名`, "type": `opponent/hero` }

### 要素数:4

* `'s `
  * { "text": `カード名`, "type": `hero/opponent` }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * " resolves"

### 要素数:5

* `'s `
  * { "text": `カード名`, "type": "opponent" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `相手のscreenName`, "type": "opponent" }
  * " draws"

### 要素数:6

* `'s `
  * { "text": `カード名`, "type": "hero" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }

### 要素数:7以上

* `'s starting hand: `
  * { "text": `自分のscreenName`, "type": "hero" }
  * "'s starting hand: "
  * { "text": `カード名`, "type": "hero" }
  * ", "
  * 以下、カード名と", "を繰り返し

### 備考

* 便宜上JSONメッセージと呼んでいるが、厳密にはJSONではない。<br />文字列をダブルクォートではなくシングルクォートで囲っていたり、キー名をダブルクォートで囲ってなかったりする。
  * MTGATracker側の修正候補です...
    * そんなことはありませんでした。`print(blob)`ってのが悪かった。
* { "text": `カード名`, "type": `hero/opponent` } と言ったとき、typeはコントローラではなくオーナを指す。<br />例えば、初子さらいで奪った相手の帆凧の僧侶を相互破壊のコストとして生け贄に捧げた場合、<br />[ { "text": 帆凧の僧侶, "type": "opponent" }, " sent to graveyard ", "(Sacrifice)" ]<br />というメッセージを受け取る。

## match_complete

マッチ終了の検知と、勝者のscreenName（game.winner）取得に使う。

# MTGATrackerがWebSocketで送って**こない**JSONメッセージ一覧

いずれも、MTGATracker側でログ解析に失敗している可能性がある。

* 誘発型能力の誘発
* 起動型能力の起動
* 対象を取る呪文や能力の対象
* 占術
* 持ち時間の消費
* トークン生成
  * トークン生成はログに出ていない可能性がある