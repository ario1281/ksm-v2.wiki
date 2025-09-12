## 開発状況

<details>
<summary>ToDo List</summary>

- ☑ タイトル画面
- 楽曲選択画面
  - ☑ 楽曲情報の表示
  - ☑ 楽曲プレビュー再生
  - ☑ フォルダ表示
  - ☑ サブフォルダ表示
  - ⬜ レベルソート
  - ☑ 譜面選択とプレイ開始
  - ⬜ BTキー押下中の各種オプションおよびプレイ状況表示
  - ⬜ ジャンルアイコン
  - ⬜ Allフォルダ
  - ☑ Backボタン(Escキー)・Backspaceキーでフォルダを閉じる
- プレイ画面
  - ノーツ判定
    - BT/FXノーツの判定
      - ☑ キーボード入力
      - ⬜ ゲームパッド入力
    - LASERノーツの判定
      - ☑ キーボード入力
      - ⬜ マウスX/Y
      - ⬜ スライダーX/Y
      - ⬜ アナログスティックX/Y循環
    - ☑ 両FXボタン押下キー
  - その他ゲームロジック
    - ☑ スコア計算
    - ☑ コンボ数記録
    - ☑ ゲージ増減
    - ⬜ゲージの種類(NORMAL/EASY/HARD)
  - グラフィック
    - ☑ 背景(bg)表示(※画像ファイル名による指定は未実装)
    - ☑ 背景アニメーション(layer)表示(※速度指定、画像ファイル名による指定は未実装)
    - ☑ 楽曲情報表示
    - ☑ スコア表示(※値の遅延推移表示は未実装)
    - ☑ ゲージ表示
    - ☑ コンボ数表示
    - ☑ ハイスピード設定
    - ☑ 直角LASER判定時の揺れ・エフェクト表示
    - ☑ はみ出しLASER
    - ☑ 回転エフェクト
    - ☑ 半回転エフェクト
    - ☑ ばねエフェクト(※仮完成)
    - レーンズーム
      - ☑ zoom_top
      - ⬜ zoom_top(旧バージョン)
      - ☑ zoom_bottom
      - ☑ zoom_side
      - ☑ center_split
      - ⬜ 滑らかに推移させる(旧バージョン)
      - ⬜ 不具合再現(旧バージョン)
    - ☑ 傾きの大きさ変更(NORMAL/BIGGER/BIGGEST)
    - ☑ 傾きキープ
    - ☑ 手動傾き指定
    - ⬜ 譜面停止
  - 音声エフェクト
    - ☑ Retrigger、Gate、Flanger、Bitcrusher、Wobble、Tapestop、Echo、Sidechain、PEAK、HPF、LPF
    - ⬜ PitchShift、Phaser
    - ⬜ SwitchAudio
    - ⬜ f/fp音源指定
    - ☑ ピーキングフィルタの遅延時間(pfilterdelay)
    - ⬜ ピーキングフィルタの強さ指定(pfiltergain)のPEAK/HPF/LPFへの反映
  - 効果音再生
    - ☑ 直角LASERの効果音(※種類変更は未実装)
    - ☑ ASSIST TICK
    - ⬜ 効果音付きチップFXノーツ(描画実施済)
  - ユーザー定義エフェクト
    - ☑ #define_fx/#define_filter
    - ⬜ 途中パラメータ変更
  - ☑ プレイ前のスプラッシュ画面(※hispeed以外表示)
- ☑ リザルト画面
- OPTION画面
  - ☑ 基本設定
  - ☑ キーコンフィグ
- 各種機能
  - ☑ 多言語サポート
  - ☑ config.iniの保存・読み込み
  - ☑ スコア保存・読み込み
  - ⬜ プレイヤー切り替え
  - ☑ 各画面のBGM再生
  - INPUT GATE
    - ⬜ INPUT GATE画面からのダウンロード
    - ⬜ INPUT GATE画面での自動アップデート
    - ⬜ 解禁条件の反映および条件達成時のポップアップ表示
  - ⬜ Twitterへのリザルト投稿
  - ⬜ インターネットランキングシステム
  - ⬜ conf.iniによるフォルダ一括指定
  - ⬜ foldername.csvによる表示フォルダ名変更
  - ☑ オートプレイ
  - ⬜ AUTO SYNC
  - ⬜ コースモード
  - ⬜ 楽曲名・アーティスト名の画像表示

</details>

こちらを参考\
https://github.com/kshootmania/ksm-v2/wiki



## 資料

- お気に入りフォルダ\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/select.hsp#L2672-L2837

- All or 通常フォルダ\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/select.hsp#L2839-L2969

- ばねエフェクト\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_draw_frame.hsp#L675-L682

<details>
<summary>保留</summary>

- 譜面停止\
libkson:\
https://github.com/kshootmania/libkson/blob/7d392ca88d1c93c458e6e8e22c49d69030ed4944/src/io/ksh_io.cpp#L1630-L1650 \
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_chart_load.hsp#L683-L701 \
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_update.hsp#L27-L31 \
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_utils.hsp#L271-L280 \
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_utils.hsp#L249-L264 \
ksm-v2:\
https://github.com/ario1281/ksm-v2/blob/3697973ce826200d65755ca3c32be165fbcd16cb/kshootmania/src/music_game/scroll/highway_scroll.cpp#L150-L153

- 効果音付きチップFX\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_chart_load.hsp#L1642-L1650 \
ksm-v2:\
https://github.com/ario1281/ksm-v2/blob/1708b6f79020bf9f6d618d161e569265280fb240/kshootmania/src/music_game/audio/audio_effect_main.cpp#L304-L401 \
libkson:\
https://github.com/kshootmania/libkson/blob/7d392ca88d1c93c458e6e8e22c49d69030ed4944/src/io/ksh_io.cpp#L1853-L1860

- SwitchAudio\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/play/play_audio_effects.hsp#L185-L213

</details>

<details>
<summary>優先度:低</summary>

- お気に入り追加・削除\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/select.hsp#L1736-L1751

- コースファイル\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/select.hsp#L2660-L2670

- コースファイル追加\
ksm-v1:\
https://github.com/kshootmania/ksm-v1/blob/ea05374a3ece796612b29d927cb3c6f5aabb266e/src/scene/select.hsp#L2972-L3026

</details>



## 独り言
"360 * x" にすれば回転数を描けるのでは？\
https://github.com/ario1281/ksm-v2/blob/1708b6f79020bf9f6d618d161e569265280fb240/kshootmania/src/music_game/camera/cam_pattern/cam_pattern_spin.cpp#L61 \
https://github.com/kshootmania/ksm-chart-format/blob/master/kson_format.md#cameracampatternlaserslam_event

譜面停止\
"stop"から"scroll_speed:0"に変更されている。\
https://github.com/kshootmania/ksm-chart-format/blob/master/kson_format.md#beat

最初の1度だけ実行する\
https://qiita.com/Y0KUDA/items/d77275435fdf20b9a6ac

正規表現\
https://qiita.com/yohm/items/7c82693b83d4c055fa7b

セレクト画面のselect_menuが楽曲フォルダごとの読み込みなのでファイル1つで対応ができないか要模索

chart数が0の場合も考慮した方がいいのでは？