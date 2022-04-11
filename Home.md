# TODOリスト

## version 1.5.0～

* トークン関連をしゃべるようにしたい
  * [[game_history_eventの解析]]

* 実況内容の追加（都度）
  * 例えばレジェンド・ルールによる墓地送りはしゃべらないはずなのでしゃべるようにする
  * 占術やサーチはそもそもMTGAのログに含まれているか不明なので望み薄
* exVOICE対応
  * {cid}.jsonにfileキーを追加して実行させる、実行アプリケーションはOSで選んでくれ
    * その場合、CIDが無い場合にどうにもできないという問題がある。困った。
* speaker.jsonでidx=1, 2を非必須とする
* 多言語対応
  * mtgatracker_backendにconfig.jsonを作成することになる<br />→mtgaのインスタンス作成時の引数でよくない？
    * ついでに待ち受けポート番号とかも指定できるようにする
* ゲーム中以外の実況
  * パックを剥いたり
  * ドラフトピック
* 実況条件の多様化
  * 例えばライフが減少した際に、4点以下と5点以上で異なる内容を話す
  * 例えばキーカードをドローしたりキャストしたりした場合に異なる内容を話す

# MTGATrackerがWebSocketで送ってくるJSONメッセージ一覧

* data_type
  * decklist_change (無視する)
    * decks
  * error (無視する)
    * error
  * game_state (無視する)
    * draw_odds
    * match_complete
  * message
    * authenticateResponse (無視する)
    * decisionPlayerChange (無視する)
    * game_history_event
* match_complete (無視する)

要するに、`"data_type": "message"`であり、`game_history_event`が存在するメッセージのみを実況のために扱う。

## `game_history_event`

配列。要素は辞書または文字列。<br />
1番目の要素（辞書）と2番目の要素（文字列）によって実況内容を変えられるようにする。<br />
また、実況には必ず主体を定める。自分=hero, 対戦相手=opponent。<br />

### `None`（2番目の要素無し）

* （共通）ゲーム終了（主体：自分）
  * {"text": "`screenName` won!", "type": "game"}
* （共通）ターン開始（主体：screenName）
  * { "text": "`N` / `screenName` Turn `M`", "type": "turn" }
    * `N`は自分と対戦相手を合わせたターン数、<br />`screenName`はアクティブプレイヤーの[[screenName]]、<br />`M`はアクティブプレイヤーのターン数

### `attacking`

* （共通）攻撃クリーチャー指定（主体：攻撃クリーチャーのオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * " attacking"

### `blocks`

* （共通）ブロック（主体：ブロッククリーチャーのオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * " blocks "
  * { "text": `カード名`, "type": `opponent/hero` }

### `casts`

* （共通）呪文のキャスト（主体：screenName）
  * { "text": `screenName`, "type": `hero/opponent` }
  * " casts "
  * { "text": `カード名`, "type": `hero/opponent` }

### `counters`

* （共通）呪文による打ち消し（主体：打ち消し呪文のオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * " casts "
  * { "text": `カード名`, "type": `opponent/hero` }

### `draws`

* （対戦相手）ドロー（主体：対戦相手）
  * { "text": `対戦相手のscreenName`, "type": "opponent" }
  * " draws"
* （自分）カード名をドロー（主体：自分）
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }

### `exiles`

* （共通）呪文による追放（主体：追放されるカードのオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
    * 追放効果を持つ呪文
  * " exiles "
  * { "text": `カード名`, "type": `hero/opponent` }
    * 追放されるカード

### `plays`

* （共通）土地のプレイ（主体：screenName）
  * { "text": `screenName`, "type": `hero/opponent` }
  * " plays "
  * { "text": `カード名`, "type": `hero/opponent` }

### `resolves`

* （共通）呪文の解決（主体：解決される呪文のオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * " resolves"

### `sent to graveyard`

* （共通）墓地送り（主体：墓地に送られるカードのオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * " sent to graveyard "
  * `理由`
    * "(Conjure)"
    * "(Discard)"
    * "(Destroy)"
    * "(Mill)"
    * "(Put)"
    * "(Sacrifice)"
    * "(SBA_Damage)"
    * "(SBA_Deathtouch)"
    * "(SBA_UnattachedAura)"
    * "(SBA_ZeroToughness)"
      * SBAは状況起因処理（State-Based Action）の略
    * "(nil)"
      * 立ち消え等の不明な原因

### `vs`

自分の対戦相手の[[screenName]]取得に使用する。

* ゲーム開始（主体：自分）
  * { "text": `自分のscreenName`, "type": "hero" }
  * " vs "
  * { "text": `対戦相手のscreenName`, "type": "opponent" }

### `'s `

* （共通）能力の解決（主体：カード名のオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * " resolves"
* （対戦相手）能力によるドロー（主体：対戦相手）
  * { "text": `カード名`, "type": "opponent" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `対戦相手のscreenName`, "type": "opponent" }
  * " draws"
* （自分）能力によるドロー（主体：自分）
  * { "text": `カード名`, "type": "hero" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }
* （共通）能力による追放（追放されるカードのオーナー）
  * { "text": `カード名`, "type": `hero/opponent` }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * " exiles "
  * { "text": `カード名`, "type": `hero/opponent` }

### `'s life total changed`

* （共通）ライフの変動（主体：screenName）
  * { "text": `screenName`, "type": `hero/opponent` }
  * "'s life total changed "
  * "`N` -> `M`"
    * `N`は変更前のライフ総量、<br />`M`は変更前のライフ総量

### `'s starting hand: `

* （自分）マリガンチェック（主体：自分）
  * { "text": `自分のscreenName`, "type": "hero" }
  * "'s starting hand: "
  * { "text": `カード名`, "type": "hero" }
  * ", "
  * { "text": `カード名`, "type": "hero" }
  * 以下、", "とカード名を7枚になるまで繰り返し

### `: `

* （対戦相手）呪文によるドロー（主体：対戦相手）
  * { "text": `カード名`, "type": "opponent" }
  * ": "
  * { "text": `screenName`, "type": "opponent" }
  * " draws "
* （自分）能力によるドロー（主体：自分）
  * { "text": `カード名1`, "type": "hero" }
  * ": "
  * { "text": `screenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名2`, "type": "hero" }

### 備考

* { "text": `カード名`, "type": `hero/opponent` } と言ったとき、typeはコントローラではなくオーナを指す。<br />例えば、初子さらいで奪った対戦相手の帆凧の僧侶を相互破壊のコストとして生け贄に捧げた場合、<br />[ { "text": 帆凧の僧侶, "type": "opponent" }, " sent to graveyard ", "(Sacrifice)" ]<br />というメッセージを受け取る。

# MTGATrackerがWebSocketで送ってこないJSONメッセージ一覧

いずれも、MTGATracker側でログ解析に失敗している可能性がある。

* 誘発型能力の誘発
* 起動型能力の起動
* 対象を取る呪文や能力の対象
* 占術
* 持ち時間の消費
* トークン生成
  * トークン生成はログに出ていない可能性がある

# 済リスト

## version 1.0.0

* 【済】PyInstallerによるexe化を簡便化する
  * 【済】同梱ファイル（LICENSE, readme.txt, config, etc）を自動的に同梱するようにする
    * 同梱ファイルはexe化対象ファイルと同じフォルダに置きました
    * 参考：[Using Spec Files - PyInstaller 4.5.1 documentation](https://pyinstaller.readthedocs.io/en/stable/spec-files.html#adding-data-file)
    * exe化コマンド: `pyinstaller --noconfirm commentary_backend.spec`
  * 【済】exeファイルにバージョン番号を付与する
    * 参考：[Using PyInstaller - PyInstaller 4.5.1 documentation](https://pyinstaller.readthedocs.io/en/stable/usage.html?highlight=VSVersionInfo#capturing-windows-version-data)
    * 参考：[VarFileInfo BLOCK statement - Win32 apps | Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/menurc/varfileinfo-block)
    * バージョンファイルはexe化対象ファイルと同じフォルダに置きました
  * 【没】exe以外のファイル（外部ライブラリ）を別フォルダに収めるようにする
    * できなさそう
  * リポジトリのルートで`PyInstaller <specファイル>`を実行すればOKになりました。
  * `.vscode\tasks.json`をVisual Studio Codeのビルドタスクに使えます。
* 【済】設定読み込み後に設定内容をしゃべる
* 【済】speakAloneをspeakDuoに変更
* 【済】readme.txtの作成

## version 1.0.1

* 【済】Loggerが機能していないので機能させる
  * [logging --- Python 用ロギング機能 &#8212; Python 3.9.4 ドキュメント](https://docs.python.org/ja/3/library/logging.html)
  * [pythonのlogger奮闘記 ～簡単な使い方から複数ファイルを跨る使い方まで～ - Qiita](https://qiita.com/mimitaro/items/9fa7e054d60290d13bfc)
  * あとはmtgatracker_backendのmtga_app.pyを参考にしつつ。
* speakAlone, speakOpponentOnlyのテスト
  * 【済】禁忌の調査で悲哀の徘徊者を生け贄に捧げた時にしゃべらない
  * 【済】禁忌の調査でのドロー時にしゃべらない

## version 1.1.1

* 【没】VOICEROID2だとピッチ調整パラメータが初期化されてしまう？<br />→SeikaSay2が、保存されたボイスプリセットの設定値ではなく、製品スキャン時の設定値に戻す。
* 【済】speaker.jsonにピッチ調整パラメータのみのオブジェクトを追加して、speakオブジェクトの値として保持するようにする
* 【済】SeikaSey2.exeのオプションに対応
  * CeVIOのalpha値とかoverBannerとかはテストしてない。する気もない。
* 起動時にconfig.jsonをGUIで編集できるようにする
  * [[設定画面]]
  * 参考：[【Python】tkinterを使ったGUIアプリケーションの作成方法 | OFFICE54](https://office54.net/python/tkinter/tkinter-how-to-use)
  * 参考：[【Python tkinter】ドロップダウンリスト（プルダウン）を表示：Comboboxウィジェット | OFFICE54](https://python.keicode.com/advanced/tkinter-widget-combobox.php)
  * 参考：[【Python Tkinter】Button（ボタン）の使い方：オプション引数一覧（サイズ・配置・外観） | OFFICE54](https://office54.net/python/tkinter/python-tkinter-button)
  * 参考：[Tkinter 入門: 2. Widget を配置しよう](https://www.shido.info/py/tkinter2.html)
  * 参考：[ドロップダウンリストの作成【python tkinter sqlite3で家計簿を作る】 - memopy](https://memopy.hatenadiary.jp/entry/2017/06/01/231206)
* 実況内容の追加（都度）
  * 【済】墓地送り時のreason: (SBA_Deathtouch)の追加
  * 【済】墓地送り時のreason: (Put)の追加
* [マニュアル](https://github.com/poslogithub/binary-dist/blob/main/commentary_backend_MANUAL.md)の整備
* 紹介動画の作成
* 【没】Logging errorが出力される
  * 例えば「ü」のような環境依存文字が含まれているメッセージがmtgatrackerから届いた際に、出力しようとしてエラーになる。<br />文字コード周りは鬼門なので修正しない。

## version 1.2.0

* 【済】[[設定画面]]からxxxx.jsonファイルを編集するウィンドウを表示できるようにする。
  * 参考：[【Python/tkinter】新しいウィンドウを開く(モーダル、モードレスダイアログ) | イメージングソリューション](https://imagingsolution.net/program/python/tkinter/create_windows_modal_modeless/)
  * GUIとWebSocketクライアントを並列するには？
    * 参考：[Using python websocket client with tkinter - Stack Overflow](https://stackoverflow.com/questions/32133159/using-python-websocket-client-with-tkinter)

## version 1.2.1

* カード名から<.*>を除去する（アルケミー対応）

## version 1.3.0

* 実況内容をwavファイルに書き出すバッチファイルを作成する機能を追加
  * configのデフォルト設定を更新
    * wavファイルに書き出すか否か
  * 設定画面を更新
    * wavファイルに書き出すか否かのコンボボックスを追加
  * 発話後にconfigを参照してbatファイルにSeikaSay2.exeを実行するコマンドを出力する

## version 1.4.0 ※まだ

* ゆかりねっとコネクター Neo対応
  * configと設定画面の更新
  * 発話時にゆかりねっとコネクター Neoにhttpリクエストを投げる
* AssistantSeika未起動時でも使えるようにする