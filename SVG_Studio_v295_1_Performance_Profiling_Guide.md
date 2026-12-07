# SVG Studio v295.1 — パフォーマンス計測ガイド

## v295.1 P1 — スタイラスプレビュー局所更新

v295.1では、スタイラスのプレビュー更新時に `drawSelection()` 全体を再実行せず、専用SVGグループだけを更新します。Profilerの `counters.stylusPreviewFramesLocalized` が局所更新フレーム数です。

比較する場合は、v295とv295.1で同じ端末・ブラウザー・ペン設定を使い、同程度の長さ（約1秒・5秒・15秒）のストロークを測定してください。v295.1でも `renderFreehandPreview` / `freehandPathNode` の時間は計測対象です。ここが支配的なら、次の検討対象はプレビュー専用LODです。

局所更新はまだ実機で検証されていません。対称描画、筆圧・傾き、キャンセル、確定位置を確認し、測定レポートと一緒に結果を判断します。

## 目的

v295 の P0 計測で、スタイラス描画が重くなる場所を対象端末上で特定する。計測は明示的に開始した場合だけ動作し、座標・筆跡・SVG内容・プロジェクト名などは記録しない。

## 1. 対象ビルド

- ベースライン: `SVG_Studio_v295_Performance_Profiler.html`（build `v295`）
- P1比較版: `SVG_Studio_v295_1_Stylus_Preview_Localized.html`（build `v295.1`）
- v294.5 は比較・ロールバック用として変更しない。
- 既存作品を直接使わず、空のテストドキュメントまたは複製で測定する。

## 2. 計測前チェック

ブラウザーの開発者コンソールで実行する。

```js
window.SVGStudioPenPerformanceProfiler.selfTest()
```

`ok: true` を確認する。続けて API とビルドを確認する。

```js
({
  build: document.querySelector('meta[name="svgstudio-build"]')?.content,
  profiler: typeof window.SVGStudioPenPerformanceProfiler?.start,
  privacy: window.SVGStudioPenPerformanceProfiler?.getReport()?.privacy
})
```

開いたファイルのbuild IDと `window.SVGStudioPenPerformanceProfiler` の存在を確認する。P1版では `counters.stylusPreviewFramesLocalized` も確認する。

## 3. 計測の実行

1. 描画以外の作業を一旦止める。
2. 次を実行して計測を開始する。

```js
window.SVGStudioPenPerformanceProfiler.start()
```

3. スタイラスで短い線（約1秒）、中程度の線（約5秒）、長い線（約15秒）を各2回描く。
4. それぞれで筆圧を変化させる。傾き対応端末では傾きも変える。
5. すべてのストロークを終えた後、次を実行する。

```js
const report = window.SVGStudioPenPerformanceProfiler.stop();
console.log(report);
```

6. 必要に応じて JSON を取得する。

```js
window.SVGStudioPenPerformanceProfiler.exportJson()
```

返された JSON を保存して共有する。記録はメモリー内のみで、ページを閉じると失われる。

## 4. 主な計測ステージ

| ステージ | 意味 |
|---|---|
| `appendFreehandPoint` | PointerEventサンプル処理と点追加 |
| `inputToPreviewFrame` | 入力後、プレビュー描画フレームが実行されるまで |
| `drawSelection` | 選択・オーバーレイの再構築全体 |
| `renderFreehandPreview` | ストロークのライブプレビュー描画 |
| `freehandPathNode` | SVGパスノード生成。プレビュー輪郭計算も含む |
| `geometryPayloadBuild` | Workerへ渡す数値データの準備・オブジェクト生成 |
| `geometryWorkerRoundTrip` | Worker要求から応答まで |
| `geometryWorkerWait` | 確定処理がWorker結果を待つ時間 |
| `geometryFallback` | メインスレッドでの確定パス生成 |
| `strokeFinalization` | ストローク確定処理全体 |

各ステージには count、mean、p50、p95、max、直近の処理条件が含まれる。サンプル数は各ステージ180件、直近ストロークは48件までに制限する。

## 5. 結果の読み方

- `drawSelection` と `renderFreehandPreview` が大きい場合: DOM再構築・プレビュー更新を局所化する P1 を優先する。
- `freehandPathNode` が大きい場合: 全点の輪郭再生成が負荷源の候補。プレビュー専用LODの P2 を評価する。
- `appendFreehandPoint` が大きい場合: サンプルごとの変換・割当・平滑化をさらに分解する。
- `geometryPayloadBuild` または `geometryWorkerRoundTrip` が大きい場合: 転送データ形式とWorkerの処理時間を分離する。
- `geometryFallback` が大きい場合: Worker利用不能・失敗・タイムアウトの頻度を確認する。
- p95 と max が mean より大きく離れる場合: 長ストローク、GC、フレーム待ち、Worker遅延などの一時的なスパイクを調べる。

ステージの時間は入れ子になる。例えば `drawSelection` には `renderFreehandPreview` が含まれるため、数値を単純に合計しない。

## 6. 報告テンプレート

```text
SVG Studio v295 / v295.1 P0・P1
端末：
OS：
ブラウザー／バージョン：
画面向き：
ブラウザー表示倍率：
キャンバスズーム：
ペンプリセット：

短い線：約1秒
中程度の線：約5秒
長い線：約15秒

各ステージの p50 / p95 / max：
- appendFreehandPoint:
- inputToPreviewFrame:
- drawSelection:
- renderFreehandPreview:
- freehandPathNode:
- geometryPayloadBuild:
- geometryWorkerRoundTrip:
- geometryWorkerWait:
- geometryFallback:
- strokeFinalization:

Worker状態：
FramePriorityの p95：
描画中の遅延・引っ掛かり：
筆圧・傾きの違和感：
```

## 注意

- 計測中は明示的にプロファイラをONにする。通常利用時はOFFのままにする。
- 計測コード自体にも小さなオーバーヘッドがある。結果はステージ間のボトルネック特定に使い、計測OFF時の性能そのものと同一視しない。
- この計測は処理時間と件数だけを保持する。入力座標や筆跡の形状を復元する用途には使えない。
- P0の数値を得る前にサンプル間引き、筆圧簡略化、確定パス品質の低下を実装しない。
