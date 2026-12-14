# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HDIC (Integrated Database of Hanzi Dictionaries in Early Japan / 平安時代漢字字書総合データベース) is a scholarly data repository, not a software application. The repository contains structured TSV/TXT datasets transcribed from medieval Chinese and early Japanese Hanzi dictionaries, along with sample analysis scripts.

License: CC BY-SA 4.0. Contact: ikeda.shoju@gmail.com

## Running the Statistics Tool

The primary utility script validates TSV structure and reports basic statistics:

```bash
# Basic usage (run from repo root)
python3 samples/statistics/count_basic_stats.py TSJ_entries.tsv

# With output format options
python3 samples/statistics/count_basic_stats.py TSJ_entries.tsv --format json
python3 samples/statistics/count_basic_stats.py TSJ_entries.tsv --format tsv

# Export a comment-free TSV for Excel import
python3 samples/statistics/count_basic_stats.py TSJ_entries.tsv --export-clean-tsv clean.tsv

# Write report to file
python3 samples/statistics/count_basic_stats.py KRM.tsv --output report.txt
```

Run this tool before opening any TSV in Excel or processing it with scripts to detect malformed rows, missing TAB separators, or irregular column counts.

**Before committing any change to a root-level `*.tsv`/`*.txt` dataset file, run `count_basic_stats.py` on each changed file and confirm `irregular_row_count == 0` and `max_column_count_seen` matches `column_count`.** This is not optional — several past corrections (see `samples/logs/`) were only caught after the fact because this check was skipped before committing.

If the change touches an ID that other files cross-reference (`SJID`/`SJ2ID`, `TBID`, `SYID`, `YYID`, `TSJ2ID`), also run `python3 samples/scripts/validate_hdic_integrity.py` to check that cross-file references still resolve (read-only; does not modify data). As of 2026-08 there are known pre-existing broken references unrelated to any single edit — a non-zero exit code only means *some* reference is broken, not necessarily one you just introduced; check whether the IDs you touched appear in the output before treating it as a regression.

## Editing a Single Data Row

For a small, targeted correction (one or a few rows in one file), use the `hdic-data-edit` skill (`.claude/skills/hdic-data-edit/`), which combines: locate the row, edit it, validate structure and cross-references (`hdic-tsv-validate` skill, wrapping `count_basic_stats.py` and `validate_hdic_integrity.py`), bump the header via `finalize_hdic_edit.py`, then present the diff and a proposed commit message for approval. See that skill for the full checklist, including how to handle ambiguous annotation values (do not guess their meaning — confirm with the user) and how to keep tooling commits separate from data commits.

## TSV File Conventions

All HDIC datasets follow these conventions:

- **Encoding**: UTF-8 (with optional BOM)
- **Delimiter**: TAB
- **Comment lines**: Lines beginning with `#` appear before the header and must be skipped
- **Header**: The first non-comment, non-blank line
- **Trailing empty fields**: May be omitted at end of rows (this is normal, not an error)
- **Stable IDs**: Each dataset has a stable identifier column (e.g., `SJID`, `KRID`, `SYID`, `TBID`)

## Dataset Structure

### Main entry-level files (starting points for analysis)

| File | Dictionary | Rows | Key column |
|---|---|---|---|
| `TSJ_entries.tsv` | Tenjibon *Shinsen Jikyō* | 24,381 | `SJID` |
| `KRM.tsv` | Kanchiinbon *Ruiju Myōgishō* | 32,607 | `KRID` |
| `KTB.tsv` | Kōsanji-bon *Tenrei Banshō Meigi* | 18,932 | `TBID` |
| `SYP.tsv` | Songben *Yupian* | 22,809 | `SYID` |

### Split/specialized tables

- `*_definitions.tsv` — definition-level splits (e.g., `KRM_definitions.tsv` has 86,796 rows with `Def_code` values like `和訓`, `義注`, `音注`)
- `*_wakun.tsv` — Japanese readings (*wakun*) extraction tables; use these (not main files) for wakun analysis
- `*_ndl.*` / `*_keio.tsv` — page-to-image URL mappings (NDL Digital Collections, Keio IIIF)
- `*_ndl_Seal.tsv` — IIIF crop coordinates for seal-script glyph images

Cross-references between dictionaries are embedded in the main files (e.g., `TSJ_entries.tsv` contains `TBID` and `SYID` columns linking to KTB and SYP).

## Data Handling Principles

- **Preserve original orthography**: Do not normalize or regularize variant characters (異体字) automatically
- **Katakana wakun are linguistic data**: Treat them as primary scholarly evidence, not display artifacts
- **Historical annotations**: Preserve embedded annotations exactly as they appear
- **IDS notation**: Some `Entry_original` cells contain IDS (Ideographic Description Sequences) like `⿸疒⿱龷天` for unencoded characters — handle these as-is

## KRMとの用語・値の違い(日国ID)

TSJ_wakun.tsv の `nikkoku_id` は、KRM(`krm_wakun.tsv`)の `japan_knowledge_id` に相当する。
カラム名は意図的に異なるため、**どちらかに合わせて改名してはならない**
(KRM側は https://shikeda.github.io/ で詳細なドキュメントを公開済みで、TSJ側は `nikkoku_id` のまま維持する)。

| 項目 | KRM `japan_knowledge_id` | TSJ `nikkoku_id` |
|---|---|---|
| 粒度 | 和訓単位(1和訓1行) | 見出し単位(1見出し1行) |
| 値あり | URLの「20020」以降の英数字 | 同左(20文字のID) |
| 確認できない場合 | 文字列 `null`(空値・`N/A` は不可) | `N/A` と空値が混在(整理方針は別途検討中) |
| 付随カラム | なし | `nikkoku_example_check`(用例確認の結果) |

作業時の注意:
- `nikkoku_id` の列名を変更しない。
- KRMとTSJを横断して処理する場合は、「確認できない」の表記が異なることを前提とする。
  (`null` / `N/A` / 空値を、同じ意味として扱う処理を安易に書かない)
- TSJの `N/A` と空値の扱いは、現時点では統一も変更もしない。決定後に本節を更新する。

## Analysis Tools and Libraries

Preferred Python libraries for sample scripts:

- `pandas`, `csv` — TSV processing
- `matplotlib` — visualization
- `regex` — pattern matching (supports Unicode better than `re`)
- `pathlib` — file paths

Avoid heavy frameworks. Scripts in `samples/statistics/` are designed to be self-contained.

## Directory Layout

```
HDIC/
├── *.tsv / *.txt     # Primary dataset files (root level)
├── samples/
│   ├── statistics/   # Analysis scripts (count_basic_stats.py)
│   ├── scripts/      # Reusable utility scripts (e.g. IDS/UCS matching across dictionaries)
│   ├── planning/     # Design notes (HDIC_root_files_survey.md is the authoritative file inventory)
│   ├── agents/       # AGENTS.md — agent guidance
│   └── logs/         # Change logs for data corrections
├── work/             # Scratch workspace (gitignored) — intermediate/derived files only,
│                      # never the only copy of a reusable script; promote reusable scripts
│                      # to samples/scripts/ instead of leaving them here
└── v1.2/             # Deprecated; KRM data moved to github.com/shikeda/krm
```

## Key Reference

`samples/planning/HDIC_root_files_survey.md` contains a comprehensive file-by-file inventory with column names, row counts, and structural notes for every dataset in the repository root. Consult it before writing analysis scripts.

## Commands

### Safe to run without asking

Read-only inspection commands can be run freely:

- `git status`, `git diff`, `git log`, `git show` (read-only forms)
- `python3 samples/statistics/count_basic_stats.py ...` (and other read-only scripts under `samples/`)

### Always confirm before running

- `git push` (sends data externally)
- `git commit` (unless the user has already approved the specific change)
- Any destructive filesystem operation (`rm`, overwriting a root-level `*.tsv`/`*.txt` dataset file) on files not created in the current session

## 環境・利用可能ツール
- **Rust (`rustc`, `cargo`)**: 環境で利用可能と確認できた場合、処理速度が重要なツール作成や大規模データの照合では Python の代わりに Rust の採用を検討してよい。利用不可の場合は Python を使用する。
  - `rustc`、`cargo`、`qsv` は `~/.cargo/bin` にある。
  - 非ログインシェルでは PATH に含まれず、「見つからない」と誤判定しやすい。
  - 利用可否を判断する前に、`~/.cargo/bin` が PATH になければ、コマンド先頭で `export PATH="$HOME/.cargo/bin:$PATH"` を付けて確認する。
- **CLIツール (`rg`, `qsv`)**:
  - テキスト検索は `rg` (ripgrep) が利用可能なら優先して使用する（不可なら `grep`）。
  - TSVの検品・集計・加工は `qsv` が利用可能なら優先して使用する（不可なら Python / `awk`）。
  - `qsv` 実行時は `#` コメント行をスキップするため、環境変数 `QSV_COMMENT_CHAR='#'` が未設定であればコマンド先頭で付与する。
