# 822 迷路 自動生成 + 解法表示

カテゴリ: O-games

## 概要
Recursive Backtracker アルゴリズムで迷路を自動生成し、プレイヤーが手動で探索できる。BFS/DFS による解法アニメーションも表示可能。

## 機能
- 迷路サイズ: 5×5 / 10×10 / 15×15 / 20×20
- プレイヤー操作: 矢印キー / WASD / 画面上の方向ボタン
- 新しい迷路を生成するたびに Recursive Backtracker でランダム生成
- BFS（幅優先探索）解法アニメーション
- DFS（深さ優先探索）解法アニメーション
- タイム計測（初回移動から計測開始）
- ベストタイム上位10件を localStorage に保存

## 技術仕様
- 単一 index.html / Tailwind CDN
- Canvas 描画（壁・プレイヤー・スタート・ゴール・解法パス）
- localStorage キー: `app-factory-maze-generator-solver-v1`

## 操作方法
| 操作 | キー |
|------|------|
| 移動 | 矢印キー / WASD |
| 解法表示 | BFS/DFS ボタン |
| リセット | リセットボタン |
