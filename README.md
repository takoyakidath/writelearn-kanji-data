# writelearn-kanji-data

手書き学習アプリ writeLearn（iPad）が使っている漢字データです。元のデータのライセンス（CC BY-SA）に従って、改変したものを同じライセンスで公開しています。

Kanji data used by the writeLearn iPad app, adapted from KanjiVG and KANJIDIC2 and shared under the same licenses as the originals.

## kanjivg/kanjivg.json — 書き順（stroke order）

- 元のデータ：[KanjiVG](https://kanjivg.tagaini.net) r20260714、© Ulrich Apel
- ライセンス：[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- 変更点：各文字の SVG から画（stroke）のパスだけを取り出し、1 つの JSON にまとめました。アプリにはこれを LZFSE で圧縮して入れています。

## kanjidic2/joyo-decks.json, kanjidic2/jinmei-decks.json — 漢字のノート（kanji decks）

- 元のデータ：[KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project)（Electronic Dictionary Research and Development Group）。版はファイル内の `source` に記録しています
- ライセンス：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)（[EDRDG のライセンス](https://www.edrdg.org/edrdg/licence.html)）
- 変更点：学年・画数を使って、学年別（常用漢字）と常用外の漢字のノートに分けました。常用漢字の読みは文化庁の「常用漢字表」に合わせて絞り込み、問題（読み）と答え（漢字）の形にしています。

## ライセンス

フォルダごとに元のデータと同じライセンスです（`kanjivg/` は CC BY-SA 3.0、`kanjidic2/` は CC BY-SA 4.0）。各フォルダの `LICENSE.md` を見てください。
