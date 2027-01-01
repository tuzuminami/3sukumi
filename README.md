# 3sukumi（三すくみ）

ヘビ、カエル、ナメクジの「三すくみ」を題材にした、3D 動画のコラボレーション実験場です。3 人の制作者がそれぞれ 1 体ずつを担当し、最終的に 1 つのシーンへ合成することを目指します。

| 担当 | 制作者（X） | フォルダ | 状況 |
| --- | --- | --- | --- |
| ヘビ | [@akiweb8528](https://x.com/akiweb8528) さん | [`snake/`](snake/) | 背景なし動画と連番メッシュ出力を公開 |
| カエル | [@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru) さん | [`frog/`](frog/) | Blender モデルと動きのデータを公開 |
| ナメクジ | [@tuzuminami](https://x.com/tuzuminami) | [`slug/`](slug/) | 背景なし動画を公開 |

*English summary is [below](#english-summary).*

## 途中経過

### 2027-01-01：3 体がそろいました

![ヘビ、カエル、ナメクジを 1 つの画面に合わせた途中経過の画像](collab/progress/2027-01-01-three-creatures.jpg)

ヘビとナメクジの透過動画に、カエルの 3D モデルを重ねた制作途中の画像です（12 秒の時点）。カエルは、制作者のアニメ調の絵柄をそのまま生かしています。地面と影は仮のものです。

### 2026-12-30：ヘビとナメクジ

![ヘビとナメクジを重ねた途中経過の 4 コマ](collab/progress/2026-12-30-snake-slug.jpg)

ヘビとナメクジの透過動画を、仮の背景に重ねた制作途中の画像です（左上から 1、5、8、約 11 秒の時点）。2 体は同じカメラと光の設定で描画しています。この時点では、地面、影、カエルはまだ入っていません。

## ナメクジ（背景なし、15 秒）

![ナメクジの 9 コマ一覧（透過部分は市松模様）](slug/videos/slug-nobg-preview.png)

1920×1080、24 fps、15.0 秒（360 フレーム）。背景、地面、接地影は描いていません。[`symplect3d`](https://github.com/tuzuminami/symplect3d) v0.3.0 を利用した Rust 製レンダラーで生成しています。

| ファイル | 形式 | 容量 | 用途 |
| --- | --- | --- | --- |
| [`slug-nobg-alpha.webm`](slug/videos/slug-nobg-alpha.webm) | VP9 `yuva420p`（アルファ付き） | 約 6.1 MB | ブラウザ、OBS、VP9 アルファに対応した編集ソフト |
| [`slug-nobg-black.mp4`](slug/videos/slug-nobg-black.mp4) | H.264 High@4.1、黒背景 | 約 3.1 MB | そのままの再生と共有、マスク併用の合成 |
| [`slug-nobg-mask.mp4`](slug/videos/slug-nobg-mask.mp4) | H.264、白黒アルファマット | 約 0.6 MB | Blender、After Effects、DaVinci Resolve、FFmpeg での合成 |

3 本は同じ 360 枚のフレームから作成しており、フレーム単位で対応しています。

## 合成方法

以下の `background.mp4` は、手元の背景映像に置き換えてください。

### 透過 WebM を重ねる

```bash
ffmpeg -i background.mp4 -c:v libvpx-vp9 -i slug-nobg-alpha.webm -filter_complex \
  "[0:v]scale=1920:1080,fps=24,settb=1/24,setpts=N[bg];[1:v]settb=1/24,setpts=N[fg];[bg][fg]overlay=format=auto:shortest=1,format=yuv420p" \
  -c:v libx264 -crf 17 composite.mp4
```

- `-c:v libvpx-vp9` は入力 `slug-nobg-alpha.webm` の直前に指定してください。FFmpeg の標準の VP9 デコーダーはアルファを読み込みません。
- `settb=1/24,setpts=N` は、WebM の時刻がミリ秒単位に丸められることで生じる 1 フレームのずれを防ぎます。
- Safari など、VP9 のアルファに対応していない環境では透過されません。その場合は次の方法を使ってください。

### 黒背景版とマスクで合成する

```bash
ffmpeg -i background.mp4 -i slug-nobg-black.mp4 -i slug-nobg-mask.mp4 -filter_complex \
  "[0:v]scale=1920:1080,fps=24,format=gbrp,settb=1/24,setpts=N[bg];[1:v]format=gbrp,settb=1/24,setpts=N[fg];[2:v]format=gbrp,negate,settb=1/24,setpts=N[inv];[bg][inv]blend=all_mode=multiply:shortest=1[hole];[hole][fg]blend=all_mode=addition,scale=out_color_matrix=bt709:out_range=tv,format=yuv420p" \
  -c:v libx264 -crf 17 -color_primaries bt709 -colorspace bt709 composite.mp4
```

黒背景版の色は、アルファを乗算済み（premultiplied）です。合成式は `結果 = 背景 × (1 − マスク) + 黒背景版` です。編集ソフトでマスクをトラックマット（ルミナンスマット）として使う場合は、素材のアルファ解釈を「乗算済み（黒）」にしてください。「ストレート」のまま合成すると、輪郭が暗くなります。

## カメラ、スケール、光を合わせる

[`slug/metadata.json`](slug/metadata.json) に次の情報を記録しています。

- 座標系: 右手系、Y-up、単位は mm、地面は y = 0
- ナメクジの寸法: 体長 62 mm、幅は最大約 11.7 mm、高さは最大約 8.5 mm
- カメラ: 固定。位置、注視点、垂直画角 21°
- 主光源と輪郭光の方向
- 1 秒ごとの頭と尾の位置（ワールド座標とピクセル座標）

Blender への変換方法は [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。

## 再現手順

必要なものは、Rust 1.85 以降と、`libvpx-vp9` と `libx264` を含む FFmpeg です。初回のビルドでは、依存クレートの取得にネットワーク接続が必要です。

```bash
git clone https://github.com/tuzuminami/3sukumi
cd 3sukumi/slug
cargo run --release
```

`slug/frames/` に 360 枚の RGBA PNG を書き出した後、`slug/videos/` の 4 ファイルと `slug/metadata.json` を上書きします。描画時間の目安は、Apple M3 Pro で 3 スレッド（`RAYON_NUM_THREADS=3`）を使用して約 7 分です（エンコードを除く）。

主なオプションは次のとおりです。

```bash
cargo run --release -- --frames 0,180,359      # 指定したフレームのみ描画
cargo run --release -- --frames 0..120         # 範囲を指定して描画（終端は含まない）
cargo run --release -- --resume                # 描画済みのフレームを飛ばして再開
cargo run --release -- --encode-only           # 描画済みのフレームからエンコードのみ実行
```

同じ環境では、スレッド数を 1 と 3 に変えても同じフレームが得られることを確認しています。異なる OS や CPU の間で画素単位に一致するかは、確認していません。

## 参加方法

修正や改善の提案は、Issue または Pull Request で受け付けます。フォルダ構成や動画の容量の目安は [CONTRIBUTING.md](CONTRIBUTING.md) にまとめています。

## ライセンス

[MIT License](LICENSE)

## English summary

**3sukumi** is a collaborative 3D video playground based on the Japanese "sansukumi" (three-way deadlock) of a snake, a frog and a slug. The snake is assigned to [@akiweb8528](https://x.com/akiweb8528), the frog to [@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru) and the slug to [@tuzuminami](https://x.com/tuzuminami).

**Work in progress (2027-01-01):** all three creatures now appear in one picture, as shown in the [progress image](collab/progress/2027-01-01-three-creatures.jpg). The frog keeps its cel-shaded look. The ground and the shadows are provisional. The snake clip and its mesh exporter are in [`snake/`](snake/), and the frog's Blender model and motion data are in [`frog/`](frog/). An [earlier image](collab/progress/2026-12-30-snake-slug.jpg) shows the snake and the slug only.

The slug is available now as a 15 s, 1920×1080, 24 fps clip with no background, in three forms: VP9 WebM with alpha, H.264 over black, and an H.264 alpha matte. The black version is premultiplied by alpha. Camera, scale and light directions are in [`slug/metadata.json`](slug/metadata.json). To reproduce, run `cargo run --release` in `slug/` (Rust 1.85 or later and FFmpeg with `libvpx-vp9` and `libx264`). Contributions are welcome through issues and pull requests.
