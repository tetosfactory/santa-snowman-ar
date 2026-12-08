# サンタと雪だるまといっしょに写真をとろう！（Web AR）

QR コードからスマホで開くと、サンタクロースと雪だるまを AR で床に呼び出し、2人のとなりに立って記念撮影ができるページです。アプリのインストールは不要です。

- 3D 表示・AR: [`<model-viewer>`](https://modelviewer.dev/)
  - iPhone / iPad: AR Quick Look（Safari）
  - Android: WebXR（Chrome。床が見つかるまで案内を表示）→ 使えない端末は Scene Viewer
- モデル: `models/santa_snowman_anim.glb`（Blender で制作。サンタ約1.0m・雪だるま約0.87m、2体をくっつけて配置（横幅約1.5m））
- AR 中は 2 本指で拡大・縮小できます（`ar-scale="auto"`）
- 動きは4種類（ふつう・ジャンプ・ダンス・くるくる）。ボタンを選ぶと、その動きのまま AR で呼び出します
  - Android/ブラウザ: `models/santa_snowman_anim.glb`（アニメーション `jump` 1秒・`dance` 2秒・`spin` 3秒）
  - iPhone: `models/santa_snowman_{still,jump,dance,spin}.usdz`（1ファイル1つの動き。Blender の `blender/animate.py` で作成）

## 公開

GitHub Pages（`main` ブランチの `/`）で公開しています。
