# Japanese Mojibake Benchmark / 日本語文字化け復元ベンチマーク

日本語の文字化け（mojibake）と、その元の文章を対にしたデータセットです。文字化けを元に戻すツールやライブラリの評価・テストに使えます。

A dataset of garbled Japanese text (mojibake) paired with the original text, for testing and comparing tools that repair it.

作成：[もじばけ変換](https://mojibakehenkan.com/)（ブラウザだけで文字化けを復元・作成できる無料ツール）

## 中身 / Contents

| ファイル | 内容 |
|---|---|
| `data/cases.json` | 全ケースと文字化けの種類の説明。文字列はそのまま入っています |
| `data/cases.tsv` | 同じ内容の TSV。セル内の `\` タブ CR LF は `\\` `\t` `\r` `\n` にエスケープ |

各ケースの列 / Fields:

| 列 | 意味 |
|---|---|
| `id` | `<カテゴリ>-<文字化けの種類>-<元の文章の SHA-256 先頭 8 桁>`。内容だけで決まるので、版を重ねても同じケースの ID は変わりません |
| `category` | 元の文章の場面：`mail` メール、`csv` CSV、`address` 住所、`bank` 銀行明細の半角カナ、`ui` 画面の文言、`literature` 著作権の切れた文学作品、`mixed` 英数字や記号の混在 |
| `mistake` | どの文字コードをどれとして読み違えたか（下表） |
| `lossy` | 読み違えでバイトが失われたか。`true` のケースは入力だけからは元の文章を完全には決められません |
| `input` | 文字化けした文章。読み違えは WHATWG `TextDecoder`（ブラウザと同じ）で行い、失われたバイトは `�`（U+FFFD）になっています |
| `expected` | 元の文章（正解） |

## 文字化けの種類 / Kinds of mojibake

| `mistake` | 起きたこと |
|---|---|
| `utf8_as_sjis` | UTF-8 の文章を Shift_JIS として読み込んだ（例：`縺薙ｓ縺ｫ縺｡縺ｯ`） |
| `sjis_as_utf8` | Shift_JIS の文章を UTF-8 として読み込んだ |
| `utf8_as_euc` | UTF-8 の文章を EUC-JP として読み込んだ |
| `sjis_as_euc` | Shift_JIS の文章を EUC-JP として読み込んだ |
| `utf8_as_1252` | UTF-8 の文章を Windows-1252 として読み込んだ（例：`ã“ã‚“ã«ã¡ã¯`） |
| `sjis_as_1252` | Shift_JIS の文章を Windows-1252 として読み込んだ |
| `euc_as_1252` | EUC-JP の文章を Windows-1252 として読み込んだ |
| `percent_utf8` | URL などの UTF-8 パーセントエンコーディング |
| `html_entity` | HTML の数値文字参照（`&#12354;` など） |

## 評価のしかた / How to score

ツールの出力の第一候補が `expected` と一字一句同じなら正解、とするのがいちばん単純です。
`lossy` が `true` のケースは情報が失われているため、失われた部分を推測で補うツールでは「推測した文字を除いて一致」などの基準を別に決めてください。
`sjis_as_utf8` や `utf8_as_euc` は大部分のバイトが失われるので、理論上ほとんど復元できません。

## ベースライン / Baseline

既存のツールを v1.0 にかけた結果です。出力が `expected` と一字一句同じケースだけを正解として数えています。

Results of an existing tool on v1.0. A case counts as solved only when the output equals `expected` exactly.

| `mistake` | ケース数 / Cases | [ftfy](https://github.com/rspeer/python-ftfy) 6.3.1 |
|---|---:|---:|
| `utf8_as_sjis` | 54 | 0 |
| `sjis_as_utf8` | 52 | 0 |
| `utf8_as_euc` | 54 | 0 |
| `sjis_as_euc` | 52 | 0 |
| `utf8_as_1252` | 54 | 46 |
| `sjis_as_1252` | 52 | 0 |
| `euc_as_1252` | 52 | 0 |
| `percent_utf8` | 54 | 0 |
| `html_entity` | 54 | 46 |
| 合計 / Total | 478 | 92 (19%) |

ftfy は主に UTF-8 を Windows-1252 などとして読んだ文字化けを直すライブラリで、Shift_JIS や EUC-JP がからむ文字化けは対象にしていません。

ftfy mainly fixes UTF-8 decoded as Windows-1252 and similar encodings; mojibake involving Shift_JIS or EUC-JP is outside its scope.

```python
import json, ftfy  # pip install ftfy==6.3.1

cases = json.load(open("data/cases.json", encoding="utf-8"))["cases"]
solved = sum(ftfy.fix_text(c["input"]) == c["expected"] for c in cases)
print(solved, len(cases))  # 92 478
```

## 版 / Versions

データは GitHub のリリース（`v1.0` など）ごとに版を付けます。スコアを報告するときは版も書いてください。ケースの ID は版をまたいで変わりません。

Each GitHub release (`v1.0`, …) is a version of the data. Please state the version with any score; case ids stay the same across versions.

## 元の文章について / About the texts

元の文章は、このデータセットのために書いた短文か、著作権の保護期間が終わった作品（夏目漱石、芥川龍之介、宮沢賢治）の短い一節です。
名前・住所・番号はすべて架空で、実在の人の文章や、ツールの利用者が入力した文章は含みません。

## ライセンス / License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)。利用・改変・再配布・商用利用ができます。
使うときは出典として「[もじばけ変換](https://mojibakehenkan.com/) 日本語文字化け復元ベンチマーク」と、このリポジトリへのリンクを示してください。

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Japanese Mojibake Benchmark by [Mojibake Henkan](https://mojibakehenkan.com/)" with a link to this repository.
