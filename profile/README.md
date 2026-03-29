# ContextOS StateLens

`StateLens` は、コンテキスト（状態）を可視化するためのアプリシリーズです。  
この組織では、シリーズの実装・仕様・実験コードを管理しています。

## StateLens : Gaze

`StateLens : Gaze` は、MEMEデバイスからBLEで取得したセンサーデータをiPhone上で可視化するアプリです。

- BLE接続（スキャン / 接続 / 通知購読）
- 接続状態表示（成功: 青 / 失敗: 赤 + 理由表示）
- センサーデータのリアルタイム表示（1秒更新）
  - 水平値
  - 垂直値
  - まばたき強度
  - 受信時刻 / 表示更新時刻 / 生データHEX
- 値更新時の緑点滅表示
- 視線マップ（現在点 + 軌跡）
- 9点キャリブレーション
- 接続安定化（自動再試行）

## Repository

- [StateLens-Gaze](https://github.com/contextos2026-statelens/StateLens-Gaze)

## Notes

JINS公開SDK終了（2024-05-20案内）に伴い、BLEパーサは実機挙動に基づいて継続改善しています。
