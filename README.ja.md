# TauSQL

[English](README.md) | 日本語

ローカルの **DuckDB** を GUI で快適に扱えるデスクトップアプリです。CSV / TSV / Parquet / JSON / Excel をドラッグ＆ドロップで取り込み、SQL での分析・統計確認・グラフ化・エクスポートから、Python / DuckDB CLI / AI エージェントとの連携まで手元で完結できます。

- **公式サイト:** https://tauleap.com/product/tausql/
- **ダウンロード:** [GitHub Releases](https://github.com/tau-leap/tausql/releases/latest)
- **公式チュートリアル:** https://tauleap.com/product/tausql/ja/tutorial/
- **デモ動画:** https://youtu.be/vQSogDeNN4w
- **サポート:** support@tauleap.com

---

## TauSQL の特徴

- **完全ローカル・プライバシー重視:** アカウント登録・サインイン・テレメトリ送信なし。データはすべて手元の DuckDB ファイルに保存されます。
- **DuckDB による高速処理:** データベースサーバーの構築不要で、数百万〜数千万行級のデータもデスクトップ上で軽快に集計できます。
- **取り込みから外部連携まで一気通貫:** ドラッグ＆ドロップ取り込み、SQL 実行、表・統計・グラフ表示、ファイル書き出し、Python / CLI / AI 連携を 1 つのアプリで完結できます。

---

## 対応環境・ダウンロード

[GitHub Releases](https://github.com/tau-leap/tausql/releases/latest) または [公式サイト](https://tauleap.com/product/tausql/) からインストーラーをダウンロードしてください。

| OS | アーキテクチャ | 配布形式 |
| --- | --- | --- |
| **macOS** | Apple Silicon (`aarch64`) | `.dmg` |
| **Windows** | x64 | NSIS インストーラー (`.exe`) |
| **Linux** | x86_64 | `.deb` / `.AppImage` / `.rpm` |

- **自動更新フィード:** [`latest.json`](https://github.com/tau-leap/tausql/releases/latest/download/latest.json)

---

## 主な機能

### データ取り込み
- **ローカルファイル:** CSV / TSV / Parquet（`.parquet`, `.pq`）/ JSON / JSONL / NDJSON / Excel（`.xlsx`, `.xls`）および gzip 圧縮ファイル（`.csv.gz`, `.tsv.gz`, `.json.gz`, `.jsonl.gz`, `.ndjson.gz`）をドラッグ＆ドロップまたはファイル選択で取り込み。
- **プレビュー＆自動型判定:** 列数・ヘッダー有無・推定データ型を取り込み前に確認。新規テーブル作成、既存テーブルへの追記（新規カラムの自動 `ADD COLUMN` 確認対応）、11 件以上の CSV / TSV を 1 テーブルへ一括マージ *(Pro)* に対応。
- **URL・クラウド取り込み:** HTTP(S) URL からの直接取り込みに加え、Amazon S3（`s3://`）・Google Cloud Storage（`gs://`）*(Pro)* に対応。
- **OS からの関連付け起動:** Finder / エクスプローラー / ファイルマネージャーからデータファイルや `.duckdb`・`.sql` を直接開けます。

### SQL エディタ＆探索
- **複数文の実行とタブ表示:** セミコロン区切りの複数 SQL を実行し、結果をタブごとに確認。
- **編集支援:** テーブル・カラム名補完、SQL フォーマット（`Shift+Alt+F` / `⇧⌥F`）、`EXPLAIN` 実行計画表示、実行キャンセル（`Cmd+.` / `Ctrl+.`）、`.sql` ファイルの読み込みに対応。
- **履歴管理:** **QueryHistory** で過去の SQL をお気に入り・名前付きで管理・再実行でき、**File** ビューでテーブルごとの取り込み履歴を確認できます。

### 結果ビュー・可視化・エクスポート
- **結果テーブル:** 仮想スクロールによる高速表示、列フィルタ・ソート、TSV / GFM Markdown 表としてのクリップボードコピーに対応。
- **統計プロフィール＆グラフ:** 結果エリアで **Table**（表）・**Stats**（`SUMMARIZE` による統計プロフィール *(Pro)*）・**Chart**（棒グラフ・折れ線グラフ）をワンクリックで切り替え。
- **エクスポート:** CSV / TSV（文字コード・改行コード・区切り文字・囲み文字・全件/選択行を指定可能）、Excel（`.xlsx`）、Parquet *(Pro)*、JSON *(Pro)*、NDJSON *(Pro)* への書き出し、および結果の新規テーブル保存 *(Pro)* に対応。

### テーブル管理＆マルチ接続
- **サイドバー接続:** アプリ内ローカル DB に加え、手元の既存 `.duckdb` ファイルのアタッチやリモート Quack / DuckLake 接続に対応。
- **構造管理:** **Structure** ビューでスキーマ確認、テーブルのリネーム・削除、列の型変更 *(Pro)* を実行可能。

### CLI（`tausql` コマンド）
ターミナルから GUI と同じ取り込み処理を実行したり、`.sql` ファイルを GUI エディタで開いたりできます（`PATH` 設定は **設定 → 一般** から確認・導入可能）。

```bash
tausql import ./data.csv                 # ファイル名からテーブル名を自動決定
tausql import ./data.csv -t my_table     # テーブル名を指定して取り込み
tausql import ./more.csv -t my_table -a  # 既存テーブルへ追記
tausql import './part*.csv' -t big       # ワイルドカードで複数ファイルを取り込み
tausql import ./query.sql                # GUI の SQL エディタで開く
```

### 外部ツール＆AI 連携（ローカル Quack サーバー / DuckDB UI）
- **ローカル Quack サーバー（`quack:localhost`）:** 画面下部のステータスバーから起動・停止でき、TauSQL 内のテーブルやアタッチ済み `.duckdb` ファイルを **Python**・**DuckDB CLI**・**AI エージェント**（Claude Code / Codex 等）からローカルのまま参照できます。
- **AI エージェント向けスキル同梱:** Quack 接続手順をまとめた Agent Skill（[`quack-connect/SKILL.md`](quack-connect/SKILL.md)）をこのリポジトリに収録しています。
- **DuckDB UI:** ステータスバーから DuckDB 公式のローカル Web UI（`http://localhost:4213`）を起動してブラウザで開けます。

---

## クイックスタート

1. [GitHub Releases](https://github.com/tau-leap/tausql/releases/latest) から TauSQL をダウンロードしてインストールします。
2. アプリを起動し（サインイン不要）、CSV / Parquet / JSON / Excel ファイルをウィンドウにドラッグ＆ドロップします。
3. プレビューを確認して **インポート** を押すと、すぐに SQL 実行・統計・グラフ・書き出しができます。

詳しい操作手順は [公式チュートリアル](https://tauleap.com/product/tausql/ja/tutorial/) もご覧ください。

---

## データの保存場所・プライバシー

取り込んだテーブルはローカルの DuckDB ファイルに保存され、アプリを再起動しても保持されます。

- **macOS:** `~/Library/Application Support/com.tauleap.tausql/main.duckdb`
- **Windows:** `%APPDATA%\com.tauleap.tausql\main.duckdb`
- **Linux:** `~/.local/share/com.tauleap.tausql/main.duckdb`

アカウント登録や利用状況のアナリティクス収集は行っていません。

---

## 料金（Free / Pro）

初回 **10 日間の全機能無料トライアル** 付き。トライアル終了後も、基本機能はずっと無料で使えます。

- **Pro プラン:** 月額 **$2.99** / 年額 **$24.99** / 買い切り **$49.99**
- **主な Pro 機能:** S3 / GCS クラウド取り込み、11 件以上の CSV / TSV 一括マージ、統計プロフィール（`Stats`）、Parquet / JSON / NDJSON エクスポート、クエリ結果の新規テーブル保存、列の型変更

---

## このリポジトリについて

このリポジトリは TauSQL の公開 README・リリース配布物・AI エージェント向け接続スキル（[`quack-connect/SKILL.md`](quack-connect/SKILL.md)）をホストしています。

ご質問・不具合報告・ご要望は **support@tauleap.com** までご連絡ください。
