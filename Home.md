## 開発状況

https://github.com/kshootmania/ksm-v2/wiki

## 資料

- spinの回転数

  "360 * x" にすれば回転数を描けるのでは？\
  https://github.com/ario1281/ksm-v2/blob/1708b6f79020bf9f6d618d161e569265280fb240/kshootmania/src/music_game/camera/cam_pattern/cam_pattern_spin.cpp#L61 \
  https://github.com/kshootmania/ksm-chart-format/blob/master/kson_format.md#cameracampatternlaserslam_event

- effectについて\
  https://github.com/ario1281/ksm-v2/blob/cac2d5a95913d2424637417f3bb74a54a2ee84a1/ksmaudio/src/stream.cpp#L66 \
  https://github.com/ario1281/ksm-v2/blob/cac2d5a95913d2424637417f3bb74a54a2ee84a1/ksmaudio/src/stream.cpp#L137

- 高BPMの場合の直角\
  https://github.com/ario1281/ksm-v2/blob/082c7fdb8f11006c2b90eb43f3ecae075c52daf9/kshootmania/src/MusicGame/Graphics/Highway/Note/LaserNoteGraphics.cpp#L69 \
  https://github.com/ario1281/ksm-v2/blob/082c7fdb8f11006c2b90eb43f3ecae075c52daf9/kshootmania/src/MusicGame/Graphics/Highway/Note/LaserNoteGraphics.cpp#L78

  ※懸念として、高BPM(ex:BPM999)の16分だと直角が見づらくなる(見た目が32分になって重なってしまうのではないか？)

- ハイスピ部分\
https://github.com/kshootmania/ksm-v2/blob/082c7fdb8f11006c2b90eb43f3ecae075c52daf9/kshootmania/src/Ini/ConfigIni.cpp#L319 \
https://github.com/kshootmania/ksm-v2/blob/082c7fdb8f11006c2b90eb43f3ecae075c52daf9/kshootmania/src/Scenes/PlayPrepare/PlayPrepareScene.cpp#L56 \
https://github.com/kshootmania/ksm-v2/blob/082c7fdb8f11006c2b90eb43f3ecae075c52daf9/kshootmania/src/Scenes/Play/PlayScene.cpp#L69-L70

- 色加算\
https://massie0414.com/index.php/opensiv3d/11767/ \
https://github.com/ario1281/ksm-v2/blob/c2d9f706aa00993adf3a96e8edd3b7257bf281df/kshootmania/src/MusicGame/Graphics/Highway/Note/LaserNoteGraphics.cpp#L320-L332

- [issue#85](https://github.com/kshootmania/ksm-v2/issues/85) \
https://github.com/ario1281/ksm-v2/blob/40c9cb71ea2485666cf05637c73157c188635060/kshootmania/src/Scenes/Select/SelectDifficultyMenu.cpp#L59

- \
https://github.com/kshootmania/ksm-v2/blob/40c9cb71ea2485666cf05637c73157c188635060/kshootmania/src/MusicGame/Graphics/GraphicsMain.cpp#L149

<details>
<summary>開発者に投げたほうがいい</summary>

- Twitter(現:X)への投稿
  - cprlib\
    https://github.com/libcpr/cpr
  - libcurl\
    https://curl.se/libcurl/

</details>

## KSON Format 追加/修正案 (暫定)

- overlap(stretch_scale)

  音源の伸縮を可能とするeffectの追加\
  某ツマミゲーの"隠しコマンド"

  まだ未テストの為、用確認

- `overlap`：This effect changes in speed.
  - `time_scale` (length, default:1.5)
    - Sound play speed
  - `mix` (rate, default:0%>100%)
    - Blending ratio of the original audio and the effect audio

----

- camera.cam.pattern.laser.slam_event.spin[] 修正案

  spinにもCamPatternInvokeがあってもいいと思う。(主に回転数)\
  half_spinにもあっていいと思うが何に使えるか用相談

  ※BPMが変わるときやstopが入るときの挙動が気になる

https://github.com/kshootmania/ksm-chart-format/blob/master/kson_format.md#cameracampatternlaserslam_eventspincameracampatternlaserslam_eventhalf_spin

#### `camera.cam.pattern.laser.slam_event.spin[]`

```
array CamPatternInvokeSpin {
    [0]: uint  // y: pulse number
    [1]: int   // direction: laser slam direction, -1 (left) or 1 (right)
    [2]: uint  // length: spin duration
    [3]: CamPatternInvokeSpinValue? // v: value
}
```

#### `camera.cam.pattern.laser.slam_event.half_spin[]`

```
array CamPatternInvokeSpin {
    [0]: uint  // y: pulse number
    [1]: int   // direction: laser slam direction, -1 (left) or 1 (right)
    [2]: uint  // length: spin duration
}
```

##### `camera.cam.pattern.laser.slam_event.spin[][1]` (OPTIONAL SUPPORT)
```
dictionary CamPatternInvokeSpinValue {
    count: uint = 1   // count of spin
}
```

## 独り言

- git\
  https://henry-lee.hatenablog.com/entry/2025/07/06/092450

- chat\
  https://note.com/re_birth_ai/n/nf5d5b08793e7 \
  https://qiita.com/k_nabe/items/1ebd799e788f9af986c0

  chart数が0の場合も考慮した方がいいのでは？

- 音源を引き延ばす方法\
  WSOLA（Waveform Similarity Overlap-Add）
