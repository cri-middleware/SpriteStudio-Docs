---
description: "公式の SpriteStudio Player ごとの違い。ブレンドモード、対応プラットフォーム、描画の制約を Player 別にまとめる。SpriteStudio は、手持ちのイラストにボーン・メッシュ・エフェクトを付けて動かす 2D アニメーションツールです。"
---

# 🧩 Player ごとの違い

すべての公式 Player は **同じコア** でアニメーションを評価します。したがって機能セットはエンジンごとに作り直されるのではなく共有されており、その一覧は
[SDK コンセプト](../sdk/concepts.md) に掲載しています。それでも差が出るのは次の 2 点です。

1. **エンジンの描画層が再現できる範囲** - 特にブレンドモードは、ホストエンジンが提供する固定機能のブレンドステートへの割り当てになります。
2. **各 Player のホストが許す範囲** - 対応プラットフォーム、ホスト自身の描画や UI の仕組み、Player の配布形態。

このページで扱うのは、この **Player 間の差分** のみです。*すべての Player に共通* する制約（シーク・逆再生の挙動、ブレンドの条件、ブラウザ要件、コアが状態計算のみを行い描画・再生は
Player に委ねている機能）は [共通の制限事項](../sdk/limitations.md) にまとめてあります。

## 🔍 ドキュメントに記載されている Player ごとの差分

| Player | 一言で言うと | 詳細 |
|---|---|---|
| **[Unity](../players/unity.md)** | uGUI（Canvas）パスにのみ、ワールドパスにはない制約がある | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForUnity/ja/limitations/) |
| **[Web](../players/web.md)** | `ssplayer-webgl` のマスクはステンシルバッファが前提 | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForWeb/ja/limitations) |
| **[Godot](../players/godot.md)** | 12 種のブレンドのうち対応は 4 種。Web 書き出しに追加要件 | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForGodot/ja/limitations/) |
| **[Flutter](../players/flutter.md)** | 描画バックエンドが 2 種類。Canvas では 2 つのブレンドでバッチングが落ちる | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForFlutter/ja/limitations/) |
| **[Ren'Py](../players/renpy.md)** | メッシュパーツ全体の色はアルファのみの近似。セーブに残るのはトラック 0 だけ | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForRenPy/ja/limitations/) |
| **[wgpu](../players/wgpu.md)** | C の Face は自前のウィンドウにだけ描画し、Web の Face は WebGPU 必須。Bevy アダプタが描画するビューは 1 つ | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForWgpu/ja/limitations/) |
| **[React Native](../players/react-native.md)** | マスクはエフェクトパーツをクリップしない。Web では何も描画されない | [制約と適用範囲](https://cri-middleware.github.io/SSPlayerForReactNative/ja/limitations) |

> [!NOTE] このページの読み方
> 以下の各節は、その Player 自身の **制約と適用範囲** ページに記載された内容の要約です。制約と適用範囲のページはどの Player も公開しており（上の表からリンクしています）。ここには Player 間で異なる点だけを残しており、すべての項目と個別のケースはそのページにあります。
>
> *すべての* Player に当てはまることは差分ではないため、ここではなく
> [共通の制限事項](../sdk/limitations.md) に記載しています。**テキストパーツと 9 スライスパーツがどの Player でもまだ描画されない**ことも、そちらに含まれます。

### Unity

**uGUI（Canvas）パス** は CanvasRenderer の「1 レンダラー = 1 メッシュ + 1 マテリアル」に合わせるため、**単一アトラス前提**（他のアトラスのパーツは正しく参照できない）で、**`Mix` / `Add` のみ**対応し、それ以外のブレンドは `Mix` に集約されます。SpriteStudio のマスク、パーツトラッキング、パーツごとのシェーダ、Timeline からの制御も使えません。ワールドパスにはこれらの制約がなく、`Mul2` は `Mul`、`Screen2` は `Screen` として描きます。

### Web

**`ssplayer-webgl` はステンシルバッファでマスクします**。ステンシルバッファの無いコンテキストではマスクを書き込めないため、マスクの外側に描くパーツはマスクされずに描かれ、マスクの内側にだけ描く設定のパーツは描かれません。RPG ツクール MZ では、ピクチャの色調とブレンドモードがアニメーションに影響しません。

ブラウザ版コンバーター `ssconverter-web` でフォルダをドロップするには File System Access API が要るため、ドロップは **Chromium 系ブラウザ限定**です。ほかのブラウザでは **Browse...** でフォルダを選択します。

### Godot

12 種のブレンドのうち**対応するのは `Mix`・`Mul`・`Add`・`Sub` の 4 種だけ**で、`Mulalpha` と `Mul2` は `Mul` として、残る 6 種は `Mix` として描かれます。プラグインは Godot のキャンバスアイテムへ直接描画するため、パーツが使えるのは `CanvasItemMaterial` が対応するモードに限られます。マスクは**エフェクトパーツをクリップしません**。

GDExtension とカスタムモジュールの 2 形態で提供され、GDExtension の **Web 書き出し** では、エクスポートプリセットの **Extensions Support** を ON にする必要があります（カスタムモジュールでは不要）。また Web はシングルスレッド（`nothread`）動作のため、COOP/COEP ヘッダーは不要です。

### Flutter

描画バックエンドが 2 種類あります。Canvas は常に使え、Web ではこれだけです。`flutter_gpu` は実行時に有効にしたとき（`--enable-flutter-gpu`）だけ使われます。Canvas では
`Sub` を 4 パス、`Invert` を 3 パスで再現するためバッチングできません。**両バックエンドとも** `Mulalpha`・`Mul2` は `Mul`、`Screen2` は `Screen` として描画されます。マスクは**どちらのバックエンドでもエフェクトパーツをクリップしません**。Web ターゲットは **developer preview** です。

ウィジェットの**パーツトラッキング**が伝えるのはトランスフォーム（位置・回転・拡縮）だけで描画順は含まないため、追従したウィジェットはパーツの間ではなくアニメーション全体の手前に描画されます。アンカーはビューと同じ矩形を覆う必要があります。

### Ren'Py

`Mulalpha`・`Mul2` は `Mul`、`Screen2` は `Screen` として描画されます。**パーツトラッキング**が伝えるのはトランスフォーム（位置・回転・拡縮）だけで描画順は含まないため、追従した子はパーツの間ではなくスプライト全体の手前に描画されます。

メッシュパーツのパーツ全体の色はアルファのみの近似です。また、エフェクトパーツが放出するパーティクルは、エディターがクリップする箇所でもマスクでクリップされません。パーツオーバーライドが届くのは、その Player 自身が再生しているパックのパーツまでで、インスタンスパーツ内部のパーツには届きません。セーブにはトラックのスタックが残らず、ロードするとトラック 0 のアニメーションだけで戻ります。個別の内容は Ren'Py 自身のドキュメントに列挙されています。

### wgpu

`Mulalpha`・`Mul2` は `Mul`、`Screen2` は `Screen` として描かれます。**C の Face は自分でデバイスを構築・所有し**、渡されたウィンドウにだけ描きます。あなたのレンダーパスへもテクスチャへも描き込めません。自前のパスへ描き込めるのは Rust と Bevy アダプタで、アプリケーションと Player は 1 つの `wgpu` に解決する必要があり、パスは **MSAA をオフ**にする必要があります。**Web の Face は WebGPU 必須**で、WebGL へのフォールバックはありません。

**Bevy アダプタ**は別クレートで、Player 側ではなく Bevy のリリースラインに追従し、一度に
1 ラインだけを対象とします。描画するビューは **1 つ**で、2 つ目のビューは警告付きでスキップされます（色を忠実に出すにはカメラに
`CompositingSpace::Srgb` も必要）。

### React Native

マスクは Normal・Mesh・Shape パーツをクリップし、**エフェクトパーツはマスクなしで描画されます**。

対応プラットフォームも狭く、**Web では何も描画されず**（Web のエントリはスタブなので、Web 向けにもビルドするアプリもそのままバンドルできます）、Windows には経路がありません。

## 🎨 ブレンドモードで差が出やすい理由

SpriteStudio のブレンドは GPU のブレンドステートとして実現されるため、再現度はホストエンジンが何を提供しているかに依存します。相当するモードがない場合、Player は失敗せずフォールバックします。上記の差分の多くが特定のモードに集中しているのはこのためです。

- **`Div2` / `Overlay2`** はパーツの背後の色を読む必要があり、GPU のブレンドステートでは表せず、出典のある計算式もないため、どの Player も `Mix` として描きます。全 Player 共通なので、上の各節には載せていません。
- **`Sub` / `Invert`** には reverse-subtract または destination-replace のステートが必要です。それを持たないエンジンでも複数パスで厳密に再現できますが、バッチングは犠牲になります。つまり差は見た目ではなくパフォーマンスとして現れることがあります。

## ➡️ 次に

- [プラットフォームの選び方](./choose-your-platform.md) - ターゲットから Player を選ぶ
- [共通の制限事項](../sdk/limitations.md) - すべての Player に共通する制約
- [サポート](../support.md) - ここに載っている差分が不具合に見える場合の報告先
