# ArgyllCMS — Spyder 2024 修正フォーク

ArgyllCMS V3.5.0 の非公式 GitHub インポートに、修正を1件入れたフォークです。**Datacolor Spyder 2024 のキャリブレーション表のオーバーフローを直し、OLED と Mini-LED の測定モードが動くようにしました。**

ArgyllCMS 本体は Graeme Gill 氏による ICC カラーマネジメントシステムで、ディスプレイ、プリンター、スキャナー、カメラのプロファイル作成をコマンドラインから行います。[NoBeggingCal](https://github.com/suica10/NoBeggingCal) や DisplayCAL のエンジンとして使われているものです。上流に公式の GitHub リポジトリがないため、このリポジトリは [argyllcms.com](https://www.argyllcms.com/) で配布されている V3.5.0 の公式ソースを起点にしています。

**最新のパッチ済みビルドは `v3.5.1-nbc.1`** です。[Releases](https://github.com/suica10/ArgyllCMS/releases) から取得できます。

## Spyder 2024 の修正

上流の V3.5.0 以前では Spyder X2 用ドライバのキャリブレーション表が X2 の表示タイプ5種分の大きさしかありませんでした。ところが Spyder 2024 の表示タイプは7種あります。

| インデックス | 表示タイプ |
|---|---|
| 0〜4 | Spyder X2 と共通の5種 |
| 5 | **OLED** |
| 6 | **Mini-LED** |

OLED か Mini-LED を選ぶと表の範囲外を読み書きしてしまい、次の症状が出ていました。

- **OLED** — 測定セットアップのゲイン値が壊れ、どの測定もチェックサムエラーで失敗する
- **Mini-LED** — ドライバオブジェクトの末尾を超えて書き込むため、結果を信用できない

修正は `spectro/spydX2.h` の1行です。`cinfo` 配列を `SPYDX2_NOCALIBS`（5要素）から `SPYD2024_NOCALIBS`（7要素）へ広げました。Spyder X2 はインデックス0〜4しか使わないため、X2 側の挙動は変わりません。詳しくは修正ブランチの `PATCH-NOTES.txt` にあります。

### パッチ済みビルドが 3.5.1 を名乗る理由

DisplayCAL / NoBeggingCal は ArgyllCMS のバージョンが 3.5.0 より新しい場合だけ Spyder 2024 の OLED と Mini-LED モードを解放します。そこでパッチ済みビルドは **3.5.1**（`ARGYLL_VERSION 0x03051`）を名乗ります。これは上流のリリースではなく、このフォークのビルド番号です。先に公開した `v3.5.0-nbc.1` は同じ修正入りで、バージョン表示は 3.5.0 のままです。

なおドライバ構造体の大きさが変わるため、パッチなしの 3.5.0 が書いた黒キャリブレーションのキャッシュ（`.spydX2_<シリアル番号>.cal`）は、パッチ済みビルドの初回実行では読み込まれず、作り直されます。

## ダウンロード

Windows x64 向けのビルド済みバイナリを各リリースに添付しています。

- **`v3.5.1-nbc.1`（推奨）** — 修正入り。3.5.1 と表示されるため、DisplayCAL 側の通常のバージョンチェックで OLED / Mini-LED モードが解放されます
- **`v3.5.0-nbc.1`** — 同じ修正入りで、バージョン表示は 3.5.0 のままです

## リポジトリの構成

- `main` — 上流 V3.5.0 をそのままインポートしたもの（タグ `v3.5.0-upstream`、コミット `03df853`）に、この README を加えています
- `fix/spyder2024-cinfo-overflow` — 修正、バージョン引き上げ、`PATCH-NOTES.txt`、Windows x64 のビルドワークフロー（`.github/workflows/build-win64.yml`、Jam ビルド）があります
- 上流の `ReadMe.txt` と `doc/` のドキュメントは Graeme Gill 氏のもので、変更していません

## クレジット

- **ArgyllCMS** — Graeme Gill 氏が作り、維持しているソフトです。色まわりの実働はすべて同氏の仕事で、このフォークが変えたのは配列の大きさ1件とバージョン番号だけです
- Spyder 2024 の修正は [NoBeggingCal](https://github.com/suica10/NoBeggingCal) で使うために用意しました

## ライセンス

上流と同じ AGPL-3.0 です。`License.txt` を見てください。

---

English: [README.md](README.md)
