mtgatracker_backendの`parser.py`で`queue_obj`として`'game_history_event'`をキーとした辞書を生成している。
この辞書がcommentary_backendにWebSocketで渡されている。
なので、`parser.py`で`game_history_event`を検索してヒットするものが、現時点でcommentary_backendに渡されているものの全て。多分。
まずはそれを列挙する。

* parse_mulligan_req_message
  * " mulligans to "
    * [[バンクーバー・マリガン|https://mtg-jp.com/coverage/ptori15/article/0015386/]]を想定した実装になっているため、ロンドン・マリガンである現在はcommentary_backendに渡されることは無い。
  * "'s starting hand: "
    * マリガンチェック
* parse_game_state_message
  * "{} / {} Turn {}".format(turn, active_player.player_name, int((turn + 1) / 2))
    * ターン開始時
  * " targets "
    * 