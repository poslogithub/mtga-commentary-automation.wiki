mtgatracker_backendの`parser.py`で`queue_obj`として`'game_history_event'`をキーとした辞書を生成している。<br />
この辞書がcommentary_backendにWebSocketで渡されている。<br />
なので、`parser.py`で`game_history_event`を検索してヒットするものが、現時点でcommentary_backendに渡されているものの全て。多分。<br />
まずはそれを列挙する。「★」付きはcommentary_backendに渡された覚えが無いもの。<br />

* parse_mulligan_req_message
  * " mulligans to "★
    * [[バンクーバー・マリガン|https://mtg-jp.com/coverage/ptori15/article/0015386/]]を想定した実装になっているため、ロンドン・マリガンである現在はcommentary_backendに渡されることは無い。
  * "'s starting hand: "
    * マリガンチェック
* parse_game_state_message
  * if "turnInfo" in message.keys():
    * "{} / {} Turn {}".format(turn, active_player.player_name, int((turn + 1) / 2))
      * ターン開始時
  * if 'annotations' in message.keys():
    * if annotation_type == 'AnnotationType_ObjectIdChanged':
      * メッセージ無し
    * if annotation_type == "AnnotationType_TargetSpec":
      * " targets "★
        * 何故commentary_backendに渡されていないかは不明。AnnotationType_TargetSpec自体は出ている。
    * if annotation_type == "AnnotationType_ResolutionComplete":
      * " resolves"
        * 呪文の解決時<br />commentary_backend側で無視している。
  * if 'gameObjects' in message.keys():
    * if "attackState" in object and object["attackState"] == "AttackState_Attacking":
      * " attacking"
        * 攻撃クリーチャー指定時
    * if "blockState" in object and object["blockState"] == "BlockState_Blocking":
      * " blocks "
        * ブロッククリーチャー指定時
  * if 'zones' in message.keys():
    * メッセージ無し
  * if message["type"] == "GameStateType_Diff" and "players" in message.keys():
    * if player_obj.current_life_total != life_total:
      * "'s life total changed "
        * ライフ増減時
  * if 'annotations' in message.keys():<br />2回目
    * if annotation_type == "AnnotationType_ZoneTransfer":
      * if category == "PlayLand":
        * " plays "
          * 土地プレイ時
      * elif category == "Draw":
        * " draws"
          * ドロー時
      * elif category == "CastSpell":
        * " casts "
          * 呪文キャスト時
      * elif category == "Countered":
        * " counters "
          * 打消し時<br />commentary_backend側で無視している。
      * elif category == "Resolve":
        * " resolves"
          * 解決時<br />commentary_backend側で無視している。
          * 前述のものと何が違うのかは不明。
      * elif category == "Exile":
        * " exiles "
          * 追放時
      * elif zone_dest == 37 or zone_dest == 33:  # TODO: get rid of this hardcoded bs
        * " sent to graveyard "
          * 墓地に置かれた時
* parse_game_results
  * if "end" not in mtga_app.mtga_watch_app.game.recorded_targetspecs:
    * " won!"
      * ゲーム終了時
* parse_match_playing
  * 対戦開始時<br />最近出ていない？
