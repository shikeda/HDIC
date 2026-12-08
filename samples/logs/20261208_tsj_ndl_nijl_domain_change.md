# TSJ_ndl.tsv の NIJL URL の修正（ドメイン置換 kotenseki → kokusho、および `/viewer/` の削除）

## 概要

`TSJ_ndl.tsv` の第5列 `NIJL_Shoryobu_micro` にある国文学研究資料館（NIJL）の
URLのドメインを、`kotenseki.nijl.ac.jp` から `kokusho.nijl.ac.jp` に置換した
（787行、`8683a3a`）。この時点ではパス部分は変えなかった。その後、新サイトでは
`/viewer/` のパスがなく画像が表示されないことが分かり、同じ787行から `/viewer/` を
削除した（`e825c1a`、後述「追加修正」）。いずれも、リンク先の移転に追随するための
修正で、データの意味は変わらない。

## 検出方法

編集者（池田証壽氏）から、置換案（対象・手順・影響範囲）が示された。案によれば、
置換後のURL（例: `https://kokusho.nijl.ac.jp/biblio/100290337/viewer/9`）は、
パスを変えずに `curl` で200が返ることが事前に確認されている（ただし、後述のとおり、
`/viewer/` を含むこのパスでは画像が表示されなかった。HTTP 200は画像表示を保証しなかった）。
旧ドメインが使えなくなった具体的な経緯（ドメインの移転、証明書の不一致）の
詳細は、案に項目として挙がっているのみで、本ログでは未確認とする。

## 問題

- `kotenseki.nijl.ac.jp` を含む行は787行。HDIC内でこのドメインが現れるのは
  `TSJ_ndl.tsv` だけである（置換前に `*.tsv`, `*.txt`, `*.md`, `*.py` を検索して確認）。
- 第5列が `#N/A` の行が2行（ファイル上の342〜343行目）ある。URLではないので置換の対象外とした。
  第5列がURLでない行はこの2行のみである。

## 修正内容

**TSJ_ndl.tsv**

- 置換: `sed -i 's#//kotenseki\.nijl\.ac\.jp/#//kokusho.nijl.ac.jp/#'`
- 変更した787行は、ドメイン部分のみが異なる。変更前後の行を、ドメイン名を揃えて
  突き合わせ、他の列・パスに差がないことを確認した。
- ヘッダー: `Version` 1.1.3 → 1.1.4、`Last update` 2022-03-27 → 2026-12-08
  （`finalize_hdic_edit.py`）。
- ヘッダー26行目付近の `NIJL_URL_micro` の説明（「Database of Pre-Modern Japanese
  Works」）は、今回は変更していない（案で任意とされたため）。名称の更新は別途検討。

コミット: `8683a3a`

## 追加修正: `/viewer/` の削除

### 問題

編集者の説明による: 国書データベースの新サイトに `/viewer/` のパスはなく、書誌詳細は
`/biblio/{書誌ID}/{コマ番号}` の形式である。ドメインを置換しただけの URL
（`https://kokusho.nijl.ac.jp/biblio/100290337/viewer/29`）では、画像が表示されない。

### 修正内容

**TSJ_ndl.tsv**

- 置換: `sed -i 's#https://kokusho\.nijl\.ac\.jp/biblio/\([0-9]*\)/viewer/#https://kokusho.nijl.ac.jp/biblio/\1/#'`
  （例: `.../biblio/100290337/viewer/9` → `.../biblio/100290337/9`）
- 置換前、`/viewer/` を含む行は787行で、すべて上記パターンに一致した
  （書誌IDはすべて `100290337`）。
- 変更した787行は、`/viewer/` を `/` に置き換えた以外の差がない
  （変更前後の行を突き合わせて確認）。`#N/A` の2行（342〜343行目）は変更していない。
- ヘッダー: `Version` 1.1.4 → 1.1.5。`Last update` は同日（2026-12-08）のため変わらない。

コミット: `e825c1a`

### 結果

- `/viewer/`: 787件 → 0件。`biblio/{ID}/{コマ番号}` の形の行: 787行。
- `count_basic_stats.py TSJ_ndl.tsv`: `irregular_row_count = 0`、
  `max_column_count_seen = 5`（`column_count = 5`）。
- 修正後のURLで画像が表示されることは、作業者（Claude）は確認していない
  （新サイトの仕様は編集者の説明による）。

## 結果（ドメイン置換 `8683a3a` の時点）

- 置換前: `kotenseki` 787件、`kokusho` 0件 → 置換後: `kotenseki` 0件、`kokusho` 787件。
- `count_basic_stats.py TSJ_ndl.tsv`: `irregular_row_count = 0`、
  `max_column_count_seen = 5`（`column_count = 5`）。
- `validate_hdic_integrity.py`: IDを変更していないため実行していない。
- 影響: krmのwebappの `setup-db` にある置換は、対象が0件になる（害はない）。
  他の環境では、HDICを `git pull` したあと `npm run setup-db` の再実行が必要。

## 未解決・要確認

- NIJLがURLを再度変更する可能性は残る（今回、1日のうちにパス形式の変更が必要になった）。
- 修正後のURL（`/viewer/` なし）で画像が表示されることの確認。
- HDICの別のビューア（`viewer.hdic.jp`）が同じURLを別の場所に持っていないかは、
  今回確認していない（`TSJ_ndl.tsv` の外のため）。
- 旧ドメインが使えなくなった具体的な経緯（移転の時期、証明書の不一致の内容）。
