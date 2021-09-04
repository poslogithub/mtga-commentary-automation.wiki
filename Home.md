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
配列の要素数と、2番目の要素（文字列）が何かによって扱いを変える。

### 要素数:1

* -
  * { "text": "`N` / `screenName` Turn `M`", "type": "turn" }
    * `N`は自分と相手を合わせたターン数、<br />screenNameはアクティブプレイヤーの[[screenName]]、<br />`M`はアクティブプレイヤーのターン数

### 要素数:2

* ` resolves`
  * { "text": `カード名`, "type": "`hero/opponent`" }
  * " resolves"

### 要素数:3

* ` vs `
  * { "text": `自分のscreenName`, "type": "hero" }
  * " vs "
  * { "text": `相手のscreenName`, "type": "opponent" }
* ` plays `
  * { "text": `screenName`, "type": "`hero/opponent`" }
  * " plays "
  * { "text": `カード名`, "type": "`hero/opponent`" }
* ` casts `
  * { "text": `screenName`, "type": "`hero/opponent`" }
  * " casts "
  * { "text": `カード名`, "type": "`hero/opponent`" }

### 要素数:4以上

* `'s starting hand: `
  * { "text": `自分のscreenName`, "type": "hero" }
  * "'s starting hand: "
  * { "text": `カード名`, "type": "hero" }
  * ", "
  * 以下、カード名と", "を繰り返し
* 

## match_complete

マッチ終了の検知と、勝者のscreenName（game.winner）取得に使う。