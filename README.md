# サンタと雪だるまといっしょに写真をとろう！（Web AR）

QR コードからスマホで開くと、サンタクロースと雪だるまを AR で床に呼び出し、2人のとなりに立って記念撮影ができるページです。アプリのインストールは不要です。

- 3D 表示・AR: [`<model-viewer>`](https://modelviewer.dev/) 4.1.0（`assets/` に同梱、ライセンスは `assets/MODEL-VIEWER-LICENSE.txt`）
  - iPhone / iPad: AR Quick Look（Safari。白い丸ボタンで写真、長おしで動画）
  - Android: Scene Viewer（Google の AR 画面。床認識が安定し、撮影ボタンあり）
    開けない端末向けに「ブラウザ版ARでひらく」ボタン（WebXR）を表示
- モデル: `models/santa_snowman.glb`（Blender で制作。サンタ約1.0m・雪だるま約0.87m、2体をくっつけて配置（横幅約1.5m））
- AR 中は 2 本指で拡大・縮小できます（`ar-scale="auto"`）

## 公開

GitHub Pages（`main` ブランチの `/`）で公開しています。
