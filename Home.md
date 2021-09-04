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

## match_complete

マッチ終了の検知と、勝者のscreenName（game.winner）取得に使う。