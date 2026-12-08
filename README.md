# サンタと雪だるまといっしょに写真をとろう！（Web AR）

QR コードからスマホで開くと、サンタクロースと雪だるまを AR で床に呼び出し、2人のとなりに立って記念撮影ができるページです。アプリのインストールは不要です。

- 3D 表示・AR: [`<model-viewer>`](https://modelviewer.dev/)
  - iPhone / iPad: AR Quick Look（Safari）
  - Android: Scene Viewer（ARCore の床認識を優先）→ 使えない端末は WebXR（Chrome）
- モデル: `models/santa_snowman.glb`（Blender で制作。サンタ約1.0m・雪だるま約0.87m、2体をくっつけて配置（横幅約1.5m））
- AR 中は 2 本指で拡大・縮小できます（`ar-scale="auto"`）

## 公開

GitHub Pages（`main` ブランチの `/`）で公開しています。
