---
description: "Godot 4 で SpriteStudio のアニメーションを再生する。.sspj をエディタに置いてノードを配置するだけで、コードは要らない。SpriteStudio は、手持ちのイラストにボーン・メッシュ・エフェクトを付けて動かす 2D アニメーションツールです。"
---

# 🕹️ SpriteStudio Player for Godot

**Godot Engine** でネイティブに SpriteStudio アニメーションを描画します。`libssruntime` を基盤としています。

> [!TIP] エディタで始まる - 最初のフレームまでコードは不要
> アドオンをコピーし、`.sspj` をエディタにドラッグし、ノードを置いてアセットを割り当てるだけです。GDScript からの制御も可能ですが、ここまでには必要ありません。

**1. 何を入れるか** - 最新の Release の
[`ssplayer-godot-extension-4.7.zip`](https://github.com/cri-middleware/SSPlayerForGodot/releases/latest/download/ssplayer-godot-extension-4.7.zip)
を取得します（名前に入っているのは、対応する Godot の最も古いバージョンです）。中の `addons` フォルダを Godot プロジェクトのルートにコピーします。エンジンの再ビルドは不要です（もう 1 つの形態は、ソースから Godot 本体に組み込むカスタムモジュールです）。

**2. `.sspj` -> `.ssab`** - `.sspj` をファイルマネージャーから、アドオンの **SS Importer** ドックへドラッグ&ドロップします。プロジェクトの中で変換されるため、別途ツールを入れる必要はありません。

**3. どう画面に出すか** - 変換された `.ssab` を 2D ビューポートへドロップします。最初のアニメーションを選んだ `SpriteStudioPlayer2D` ノードが置かれます。**SpriteStudio** ボトムパネルの **Play from start** を押すとエディタ上で再生され、シーンを実行しても再生されます。

フォルダを含めた手順は、README の[クイックスタート](https://github.com/cri-middleware/SSPlayerForGodot/blob/HEAD/README.ja.md#-gdextension-を用いたクイックスタート)にあります。

## ➡️ 次に読む

- [ドキュメント](https://cri-middleware.github.io/SSPlayerForGodot/ja/)
- [リポジトリ](https://github.com/cri-middleware/SSPlayerForGodot)
- [プラットフォームの選び方](../overview/choose-your-platform.md) - 他の Player との比較
