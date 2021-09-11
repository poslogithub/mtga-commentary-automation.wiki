# TODOリスト

## ～version 1.0.0

* 【済】PyInstallerによるexe化を簡便化する
  * 【済】同梱ファイル（LICENSE, readme.txt, config, etc）を自動的に同梱するようにする
    * 同梱ファイルはexe化対象ファイルと同じフォルダに置きました
    * 参考：[Using Spec Files - PyInstaller 4.5.1 documentation](https://pyinstaller.readthedocs.io/en/stable/spec-files.html#adding-data-file)
  * 【済】exeファイルにバージョン番号を付与する
    * 参考：[Using PyInstaller - PyInstaller 4.5.1 documentation](https://pyinstaller.readthedocs.io/en/stable/usage.html?highlight=VSVersionInfo#capturing-windows-version-data)
    * 参考：[VarFileInfo BLOCK statement - Win32 apps | Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/menurc/varfileinfo-block)
    * バージョンファイルはexe化対象ファイルと同じフォルダに置きました
  * 【没】exe以外のファイル（外部ライブラリ）を別フォルダに収めるようにする
    * できなさそう
  * リポジトリのルートで`PyInstaller <specファイル>`を実行すればOKになりました。
  * `.vscode\tasks.json`をVisual Studio Codeのビルドタスクに使えます。
* Loggerが機能していないので機能させる
* speakAlone, speakOpponentOnlyのテスト
* 【済】readme.txtの作成
* [マニュアル](https://github.com/poslogithub/binary-dist/blob/main/commentary_backend_MANUAL.md)の整備
* 紹介動画の作成

## version 1.1.0～

* 実況内容の追加（都度）
  * 例えばレジェンド・ルールによる墓地送りはしゃべらないはずなのでしゃべるようにする
  * 占術やサーチはそもそもMTGAのログに含まれているか不明なので望み薄
* exVOICE対応
  * {cid}.jsonにfileキーを追加して実行させる、実行アプリケーションはOSで選んでくれ
* SeikaSey2.exeのオプションに対応
  * 機能自体は実装済なのでテストするだけ
* 多言語対応
  * mtgatracker_backendにconfig.jsonを作成することになる
    * ついでに待ち受けポート番号とかも指定できるようにする
* ゲーム中以外の実況
  * パックを剥いたり
  * ドラフトピック
* 実況条件の多様化
  * 例えばライフが減少した際に、4点以下と5点以上で異なる内容を話す
  * 例えばキーカードをドローしたりキャストしたりした場合に異なる内容を話す

# 実況内容

## 実況するイベント

* ゲーム開始
* ゲーム終了
* マリガンチェック
* 自分のドロー
* 土地のプレイ
* 呪文のキャスト
* 攻撃クリーチャー指定
* ブロッククリーチャー指定
* 墓地送り
  * 理由によって実況内容が変わる
  * 非パーマネント呪文の解決による墓地送りは実況しない
* カードの追放
* ライフ変動

## 実況しないイベント

* 該当するメッセージがMTGATrackerから来ないため
  * マリガン
  * 非パーマネント呪文が解決されたことによる墓地送り
  * 起動型能力の起動（実況したい）
  * 誘発型能力の誘発
  * 占術（実況したい）
  * サーチ（実況したい）
* 不要と判断したため
  * 対戦相手のドロー
  * 呪文の解決
  * 能力の解決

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

配列。<br />
2番目の要素（文字列）が何かによって扱いを変える。<br />

### `None`（2番目の要素無し）

* （共通）ゲーム終了
  * {"text": "`screenName` won!", "type": "game"}
* （共通）ターン開始
  * { "text": "`N` / `screenName` Turn `M`", "type": "turn" }
    * `N`は自分と対戦相手を合わせたターン数、<br />`screenName`はアクティブプレイヤーの[[screenName]]、<br />`M`はアクティブプレイヤーのターン数

### `attacking`

* （共通）攻撃クリーチャー指定
  * { "text": `カード名`, "type": `hero/opponent` }
  * " attacking"

### `blocks`

* （共通）ブロック
  * { "text": `カード名`, "type": `hero/opponent` }
  * " blocks "
  * { "text": `カード名`, "type": `opponent/hero` }

### `casts`

* （共通）呪文のキャスト
  * { "text": `screenName`, "type": `hero/opponent` }
  * " casts "
  * { "text": `カード名`, "type": `hero/opponent` }

### `draws`

* （対戦相手）ドロー
  * { "text": `対戦相手のscreenName`, "type": "opponent" }
  * " draws"
* （自分）カード名をドロー
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }

### `exiles`

* （共通）呪文による追放
  * { "text": `カード名`, "type": `hero/opponent` }
    * 追放効果を持つ呪文
  * " exiles "
  * { "text": `カード名`, "type": `hero/opponent` }
    * 追放されるカード

### `plays`

* （共通）土地のプレイ
  * { "text": `screenName`, "type": `hero/opponent` }
  * " plays "
  * { "text": `カード名`, "type": `hero/opponent` }

### `resolves`

* （共通）呪文の解決
  * { "text": `カード名`, "type": `hero/opponent` }
  * " resolves"

### `sent to graveyard`

* （共通）墓地送り
  * { "text": `カード名`, "type": `hero/opponent` }
  * " sent to graveyard "
  * `理由`
    * "(Conjure)"
    * "(Discard)"
    * "(Destroy)"
    * "(Sacrifice)"
    * "(SBA_Damage)"
    * "(SBA_UnattachedAura)"
    * "(SBA_ZeroToughness)"
      * SBAは状況起因処理（State-Based Action）の略
    * "(nil)"
      * 立ち消え等の不明な原因

### `vs`

自分の対戦相手の[[screenName]]取得に使用する。

* ゲーム開始
  * { "text": `自分のscreenName`, "type": "hero" }
  * " vs "
  * { "text": `対戦相手のscreenName`, "type": "opponent" }

### `'s `

* （共通）能力の解決
  * { "text": `カード名`, "type": `hero/opponent` }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * " resolves"
* （対戦相手）能力によるドロー
  * { "text": `カード名`, "type": "opponent" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `対戦相手のscreenName`, "type": "opponent" }
  * " draws"
* （自分）能力によるドロー
  * { "text": `カード名`, "type": "hero" }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * ": "
  * { "text": `自分のscreenName`, "type": "hero" }
  * " draws "
  * { "text": `カード名`, "type": "hero" }
* （共通）能力による追放
  * { "text": `カード名`, "type": `hero/opponent` }
  * "'s "
  * { "text": `ability`, "type": "ability", "hover": `コスト`}
    * hoverは必須でない。
  * " exiles "
  * { "text": `カード名`, "type": `hero/opponent` }

### `'s life total changed`

* （共通）ライフの変動
  * { "text": `screenName`, "type": `hero/opponent` }
  * "'s life total changed "
  * "`N` -> `M`"
    * `N`は変更前のライフ総量、<br />`M`は変更前のライフ総量

### `'s starting hand: `

* （自分）マリガンチェック
  * { "text": `自分のscreenName`, "type": "hero" }
  * "'s starting hand: "
  * { "text": `カード名`, "type": "hero" }
  * ", "
  * { "text": `カード名`, "type": "hero" }
  * 以下、", "とカード名を7枚になるまで繰り返し

### 備考

* { "text": `カード名`, "type": `hero/opponent` } と言ったとき、typeはコントローラではなくオーナを指す。<br />例えば、初子さらいで奪った対戦相手の帆凧の僧侶を相互破壊のコストとして生け贄に捧げた場合、<br />[ { "text": 帆凧の僧侶, "type": "opponent" }, " sent to graveyard ", "(Sacrifice)" ]<br />というメッセージを受け取る。

# MTGATrackerがWebSocketで送って**こない**JSONメッセージ一覧

いずれも、MTGATracker側でログ解析に失敗している可能性がある。

* 誘発型能力の誘発
* 起動型能力の起動
* 対象を取る呪文や能力の対象
* 占術
* 持ち時間の消費
* トークン生成
  * トークン生成はログに出ていない可能性がある

# exe化

[Pythonスクリプトをexe化する | Python学習講座](https://www.python.ambitious-engineer.com/archives/3306)<br />
これを参考に、PyInstallerで頑張るぞい。