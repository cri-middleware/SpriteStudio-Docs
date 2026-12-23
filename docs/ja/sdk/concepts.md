---
description: "SpriteStudio-SDK の役割。プロジェクトを変換し、アニメーションを計算して、どのエンジンにもそのまま描画できるプランを渡す。SpriteStudio は、手持ちのイラストにボーン・メッシュ・エフェクトを付けて動かす 2D アニメーションツールです。"
---

# 💡 SDK コンセプト

**SpriteStudio-SDK** は、SpriteStudio 向けの高性能かつ**エンジン非依存**なアニメーション再生 SDK です。ラスターベースの 2D アニメ再生に必要な計算をすべて行い、そのまま描画できるプランをエンジンへ渡します。Player は「描画するだけ」で済み、SpriteStudio のアニメーション計算を再実装する必要はありません。

## 🔄 ワークフロー

1. **変換** - SpriteStudio プロジェクト（`.sspj`）を `libssconverter` で最適化バイナリ（`.ssab`）へ変換（`ssconverter-cli` / [SSConverter GUI](../players/converter.md) /
   `ssconverter-web` / Player による自動変換）。[アセットの変換](../overview/conversion.md) を参照。
2. **どこでも再生** - `.ssab` を `libssruntime` に渡すだけ。*あらゆる* `.ssab` を再生できます。対応範囲は下の一覧に、まだ対応していないことは [共通の制限事項](./limitations.md) にあります。

```mermaid
graph LR
    SS[" .sspj (+ .ssae/.ssce/.ssee/.ssse/.fnt/.ssqe)<br/>+ 画像 "]
    CLI[[" ssconverter-cli / GUI / web "]]
    CONV(" libssconverter ")
    BIN[" .ssab / .ssqb "]
    RT(" libssruntime ")
    STATE[" Part State / メッシュ<br/>+ DrawBatch プラン "]
    REND[[" 各エンジンの描画 "]]

    SS --> CLI --> CONV -. 生成 .-> BIN
    BIN --> RT
    RT --> STATE --> REND

    classDef generated stroke-dasharray: 5 5;
    class BIN generated;
```

## 🧠 Brain と Body

`libssruntime` が **Brain**（頭脳）です。現在フレームのキーフレームを評価し、ボーン行列・メッシュ変形・階層的なカラー／不透明度を計算して、エンジン共通の **`DrawBatch` プラン**を出力します。Player は **Body**（身体）で、生成された頂点を読んでプリミティブを描画します。すべての描画側が *同じ* `DrawBatch` プランを消費するため、エンジン固有の見た目のズレが構造的に排除されます。（[Player の移植](./porting.md) を参照。）

## ✅ コアが提供する機能

すべての公式 Player は `libssruntime` でアニメーションを評価します。したがって以下の機能セットはエンジンごとに作り直されるのではなく **共有** されています。

- ボーン階層とトランスフォーム、および全補間方式のキーフレーム補間（Bezier / Hermite / Linear ほか）
- メッシュ・デフォーム
- エフェクトパーツ（パーティクル）
- インスタンスパーツ
- マスク
- 9 スライスパーツ - マージン、ストレッチ／タイルの塗り方、繰り返しを含むグリッド全体をランタイムが構築するため、Player は渡された頂点を描画するだけで済みます
- シェイプパーツ - 三角形・矩形・星など、テクスチャを持たない図形です。頂点はランタイムが生成するため、Player は描画するだけで済みます
- テキストパーツ - 作画された文字列と、ビットマップフォントではそのグリフ表をランタイムが渡し、描画プラン上の位置も確保します。文字の配置と描画は Player が行います
- パーツカラー（パーツ単位のカラーブレンド）
- 作画で指定するテクスチャ変更（TextureChange） - タイムライン上でパーツ単位にテクスチャを差し替えます。ランタイムが評価して描画バッチに反映するため、バッチ単位でテクスチャをバインドする Player では個別の対応は不要です
- フレーム精度のイベント - ユーザーデータ、シグナル、オーディオ
- サブフレーム補間（基準フレームレートを超える滑らかな再生。144Hz 以上やスローモーションにも）
- アニメーション全体のミキシング／クロスフェード（トラックに積んで合成） - できることと各 Player のドキュメントは [モーションブレンド](../overview/motion-blending.md) にあります
- **Override Layer API** - 再生時にパーツのカラー・セル参照・表示状態を上書き。Player が実行時に変えられるものは [実行時にキャラクターを変える](../overview/runtime-changes.md) にあります

> [!TIP] 情報源
> この一覧は SDK の **Player 移植ガイド**に準拠しており、各項目を扱うページはガイドの目次（[`README.ja.md`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/ssruntime/docs/README.ja.md)）からたどれます。責務の境界はガイドの「はじめに → 制限事項」（[`20_limitations.ja.md`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/ssruntime/docs/10_introduction/20_limitations.ja.md)）が示しています。上記のうち 2 つ（テキストパーツとオーディオイベント）は **状態計算のみ**で描画・再生には Player 側の実装が必要であり、いくつかの機能には条件が伴います。これらと、コアが行わないことは [共通の制限事項](./limitations.md) にまとめてあります。Player 同士で異なる点は [Player ごとの違い](../overview/player-differences.md) を参照してください。

## 📚 ライブラリとツール

| コンポーネント | 役割 |
|---|---|
| [`libsspj`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/sspj/README.ja.md) | `.sspj` プロジェクト（`ssae` / `ssce` / `ssee` / `ssse` / `fnt` / `ssqe`）の解析。 |
| [`libssab`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/ssab/README.ja.md) | `.ssab` / `.ssqb` バイナリの読み書き（FlatBuffers）。 |
| [`libssconverter`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/ssconverter/README.ja.md) | `.sspj` を `.ssab` / `.ssqb` へ変換。 |
| [`libssruntime`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/libs/ssruntime/README.ja.md) | 再生の Brain。`DrawBatch` プランを出力。 |
| [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/cli/README.ja.md) | コマンドライン変換ツール（Windows / macOS / Linux）。 |

## ✨ この設計の利点

- **計算不要の統合と見た目の一貫性** - 状態計算は SDK が担い、エンジンは共通の `DrawBatch`
  を描画するだけ。
- **超コンパクトなペイロードと SIMD** - `.ssab` は列指向レイアウトとハッシュルックアップでパース負荷ほぼゼロ。ランタイムは SIMD（`f32x4`）を活用し、SIMD を持たない実行環境向けには SIMD なしの WebAssembly ビルドもある。
- **極めて高い移植性** - コアは厳格な `#![no_std]` Rust で OS／標準ライブラリに非依存。C-API や WASM で組み込め、組込機器からブラウザまで動作。

## ➡️ 次に

- [用語集](./glossary.md) - このポータルと各 Player のドキュメントで使う用語。
- [共通の制限事項](./limitations.md) - すべての Player に共通する制約。
- [フォーマット仕様](./format-spec.md) - `.ssab / .ssqb` バイナリとランタイムの `FrameData` インターフェース。
- [Player の移植](./porting.md) - 新規エンジン向けの Player を作る。
- [SpriteStudio-SDK](https://github.com/cri-middleware/SpriteStudio-SDK) - SDK 本体のリポジトリ。最新の正式な情報はこちらが基準です。
