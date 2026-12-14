# HDIC Samples Agent Guide

## General Principles

- TSV files are UTF-8
- Preserve original orthography
- Do not normalize variant characters automatically
- Katakana wakun are important linguistic data
- Historical annotations should be preserved

## Recommended Tools

Use:
- pandas
- matplotlib
- regex
- pathlib

Avoid unnecessary frameworks.

## Preferred Analyses

- frequency analysis
- dictionary comparison
- wakun analysis
- definition pattern extraction


## 環境・利用可能ツール
- **Rust (`rustc`, `cargo`)**: 環境で利用可能と確認できた場合、処理速度が重要なツール作成や大規模データの照合では Python の代わりに Rust の採用を検討してよい。利用不可の場合は Python を使用する。
  - `rustc`、`cargo`、`qsv` は `~/.cargo/bin` にある。
  - 非ログインシェルでは PATH に含まれず、「見つからない」と誤判定しやすい。
  - 利用可否を判断する前に、`~/.cargo/bin` が PATH になければ、コマンド先頭で `export PATH="$HOME/.cargo/bin:$PATH"` を付けて確認する。
- **CLIツール (`rg`, `qsv`)**:
  - テキスト検索は `rg` (ripgrep) が利用可能なら優先して使用する（不可なら `grep`）。
  - TSVの検品・集計・加工は `qsv` が利用可能なら優先して使用する（不可なら Python / `awk`）。
  - `qsv` 実行時は `#` コメント行をスキップするため、環境変数 `QSV_COMMENT_CHAR='#'` が未設定であればコマンド先頭で付与する。
