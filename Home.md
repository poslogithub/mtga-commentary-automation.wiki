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

配列。2番目の要素（文字列）が何かによって扱いを変える。

* ` vs `
  * [ { "text": 自分のscreenName, "type": "hero" }, " vs ", { "text": 相手のscreenName, "type": "opponent" }
* `'s starting hand: `
  * [ { "text": 自分のscreenName, "type": "hero" }, "'s starting hand: "

## match_complete

マッチ終了の検知と、勝者のscreenName（game.winner）取得に使う。