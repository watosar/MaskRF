# MaskRF：金属マスクのRF応答解析

[English](README.md)

16×16の二値金属マスクから、openEMSで2ポート回路の複素Sパラメータを計算するPythonライブラリです。配布名・import名・CLIはいずれも `maskrf` です。

NumPy配列・CSV・JSON・白黒PNGを受け取り、基板・給電・短絡を含むモデルを解析します。S11・S12・S21・S22をCSV・Touchstone・JSONで保存でき、ターゲットS21とのRMSEを返す採点スクリプトも用意しています。

Guoらの論文 *Dall-EM*（IMS 2025）図3(a)の回路を、外周短絡と細い給電接続を指定した再現用設定で解析しました。論文図から読み取ったHFSSのS21振幅とdB値で比較すると、10.5–18 GHzの16点（0.5 GHz間隔）でRMSEは0.58 dBでした。10.5 GHzではopenEMSの計算値がHFSSの読取値より0.88 dB低い値でした。[再現コマンド](#図3aの再現) · [比較結果](docs/reproduction-report.ja.md)

## 導入

Python 3.12と `uv` を使い、以下のコマンドはリポジトリのルートで実行します。

新規FDTD解析、形状・メッシュの生成、保存波形の再処理には、openEMS・CSXCADのPythonバインディング（PythonからC/C++の実装を呼び出す拡張モジュール）と、`libopenEMS.so`・`libCSXCAD.so` などの共有ライブラリが必要です。MaskRFはPythonバインディング経由で解析処理を呼び出し、`openEMS` 実行ファイルをコマンドとして起動することはありません。

自動ビルドの対象環境はUbuntu 24.04／x86_64です。`uv`、`git`、`cmake`、C/C++コンパイラ、Python 3.12開発ヘッダと、約5 GBの空き領域を用意してください。

```bash
uv sync --locked --inexact
```

`maskrf` コマンドは、既定ではopenEMS・CSXCADを読み込めないときに `(Y/n)` で導入を確認します。Enterまたは `y` で導入して処理を続け、`n` または入力の終端で中止します。入力せずに導入を許可するには、CLIでは `--solver-install=auto`、Pythonでは `evaluate_mask` に `install_solver=True` を指定します。[CLIの導入設定](docs/usage.ja.md#ソルバの導入) · [Python API](docs/usage.ja.md#2-python-api)

ヘルプ表示と保存済みの応答の読み込みは、ソルバの導入前でも利用できます。

導入を許可すると、openEMS-Project v0.0.36の固定コミットから共有ライブラリとPythonバインディングをビルドします。依存するUbuntuパッケージもユーザー用ディレクトリへ展開します。Pythonバインディングは、実行中のPython環境へ追加します。導入を開始するときにログの場所を表示します。

保存先は[XDG Base Directory仕様](https://specifications.freedesktop.org/basedir/latest/)に従います。

| 用途 | 保存先 | 環境変数が未指定の場合 |
|---|---|---|
| 共有ライブラリ・wheel | `$XDG_DATA_HOME/maskrf/openems-0.0.36/` | `~/.local/share/maskrf/openems-0.0.36/` |
| ダウンロード・ビルド | `$XDG_CACHE_HOME/maskrf/openems-0.0.36/` | `~/.cache/maskrf/openems-0.0.36/` |
| 導入ログ | `$XDG_STATE_HOME/maskrf/` | `~/.local/state/maskrf/` |

XDG変数が空または相対パスの場合も既定の場所を使います。共有ライブラリの読み込み設定はMaskRFが行います。

環境の同期には、追加したPythonバインディングを残す `uv sync --locked --inexact` を使ってください。Python環境を作り直した場合は、保存済みの共有ライブラリとwheelを使ってPythonバインディングを再導入できます。

この手順がビルドするソースのバージョンはopenEMS 0.0.36／CSXCAD 0.6.3です。Pythonバインディングのwheelメタデータは0.0.33／0.6.2なので、導入版の確認にはビルドしたソースの版も使います。

## 新規解析

```bash
uv run maskrf evaluate --mask examples/data/fig3a-mask.csv --out tmp/example-response
```

このコマンドは、内側短絡と一定幅の給電線を使う同梱設定で解析します。両ポートを独立に励振し、応答JSONを標準出力と `tmp/example-response/response.json` に保存します。解析には数十分以上かかります。出力先は未使用のディレクトリにしてください。

新規解析とターゲット採点をまとめて行う場合は、次のスクリプトを使います。

```bash
uv run python examples/score_mask.py --mask examples/data/fig3a-mask.csv --target examples/data/lowpass-target.csv --out tmp/example-score
```

このスクリプトは新規解析を実行し、同梱の理想ローパスターゲットに対する線形振幅のRMSEを1行で出力します。必要に応じてopenEMS・CSXCADを導入するには、`--install-solver` を指定します。[evaluateのオプション](docs/usage.ja.md#evaluate-のオプション) · [採点スクリプトのオプション](docs/usage.ja.md#採点スクリプトのオプション) · [利用方法](docs/usage.ja.md)

## 図3(a)の再現

RMSE 0.58 dBを得た比較では、外周短絡、細い給電接続、1画素4分割の格子を使いました。同じ条件で解析するには、図3(a)のマスクCSVと再現用YAMLを指定します。[マスクCSV](examples/data/fig3a-mask.csv) · [再現用YAML](examples/configs/paper_outer_terminals.yaml)

```bash
uv run maskrf evaluate --mask examples/data/fig3a-mask.csv --config examples/configs/paper_outer_terminals.yaml --out tmp/fig3a-reproduction
```

## 保存済み結果の読み込み

解析済みの結果は `load_response()` で読み込みます。

```python
from maskrf import load_response

response = load_response("tmp/example-response")
s21 = response.s[:, 1, 0]
```

読み込みだけならopenEMS・CSXCADは不要です。保存済み応答を採点する方法は[利用方法](docs/usage.ja.md#保存済み応答の採点)に記載しています。

## 詳細な使い方と検証結果

| 文書 | 内容 |
|---|---|
| [利用方法](docs/usage.ja.md) | マスクと設定、Python API、CLIと保存結果、RMSE採点 |
| [解析設定YAMLリファレンス](docs/configuration.ja.md) | 設定項目の意味、値の範囲、同梱値、格子と周波数の刻み |
| [検証レポート](docs/reproduction-report.ja.md) | 背景と目的、再現条件、HFSSとの応答比較、形状と材料の寄与 |
| [検証データ](docs/data/README.ja.md) | レポートの掲載数値と図を確認する入力データ・出典 |

## 開発時の確認

```bash
uv sync --locked --inexact
uv run ruff check .
uv run ruff format --check .
uv run pyright
uv run python -m unittest discover -s tests -v
uv run python tests/check_geometry.py
uv run python tests/check_network_extraction.py
uv build --out-dir tmp/dist
```

テストには[同梱の保存済み応答](tests/fixtures/README.ja.md)を使うため、openEMS・CSXCADの導入や過去の解析結果は不要です。

[リリース手順](docs/releasing.ja.md)

## ディレクトリ構成

| 場所 | 内容 |
|---|---|
| [src/maskrf](src/maskrf/) | ライブラリ、API、CLI、同梱標準設定とマスク |
| [examples](examples/) | 利用側のスクリプト、編集用設定、マスクとターゲット例 |
| [tests](tests/) | 保守するテストと保存済み応答のfixture |
| [scripts](scripts/) | openEMS・CSXCADのビルドと導入 |
| [docs](docs/) | 現在の利用仕様と検証結果、掲載図 |
| `tmp/`（Git管理外） | 作業用ファイル、実行結果、検証の証拠 |

## ライセンス

MaskRF本体はGNU General Public Licenseのバージョン3またはそれ以降で提供します。導入時にビルドするopenEMSとCSXCADのPythonバインディングには、それぞれGPLv3以降とLGPLv3以降が適用されます。比較に使った第三者由来データの出典と配布条件は保存データ一覧に記載しています。[MaskRFのライセンス](LICENSE) · [openEMSのライセンス情報](https://github.com/thliebig/openEMS/blob/5f36e7f3a2367123f00999491a069aed50c6f244/python/setup.py) · [CSXCADのライセンス情報](https://github.com/thliebig/CSXCAD/blob/3861f2102aa9d13fbb0edb115fe446aeca6a0c13/python/setup.py) · [データの出典と配布](docs/data/README.ja.md#データの出典と配布)
