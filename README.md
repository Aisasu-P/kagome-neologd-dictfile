# kagome-neologd-dictfile

[kagome](https://github.com/ikawaha/kagome) 向けにビルドした [mecab-ipadic-NEologd](https://github.com/neologd/mecab-ipadic-neologd) の辞書ファイルです。

Go パッケージとしてではなく、**単体の辞書ファイル（`.dict`）** として配布しています。
言語やビルド環境を問わず、辞書ファイルをダウンロードしてそのまま利用できます。

> [!NOTE]
> Go パッケージとして利用したい場合は、kagome 作者による
> [ikawaha/kagome-dict-ipa-neologd](https://github.com/ikawaha/kagome-dict-ipa-neologd) を検討してください。

## ビルド元の情報

| 項目 | 値 |
|------|------|
| NEologd バージョン | 20200910 |
| ベース辞書 | mecab-ipadic-2.7.0-20070801 |
| kagome-dict | [github.com/ikawaha/kagome-dict](https://github.com/ikawaha/kagome-dict) v1.0.8 |

## ダウンロード

[Releases ページ](https://github.com/Aisasu-P/kagome-neologd-dictfile/releases) から所望のリリースを選び、アセットに添付されている辞書ファイル（`ipa-neologd.dict`）をダウンロードしてください。

## 使い方

```go
import (
	"github.com/ikawaha/kagome-dict/dict"
)

// ダウンロードした辞書ファイルのパスを指定してロード
d, err := dict.LoadDictFile("path/to/ipa-neologd.dict")
if err != nil {
	// error handling
}
```

詳細は [kagome-dict のドキュメント](https://pkg.go.dev/github.com/ikawaha/kagome-dict@v1.0.8/dict) を参照してください。

## ライセンス

本パッケージ全体は **Apache License, Version 2.0** のもとで頒布しています。詳細は [LICENSE-2.0.txt](./LICENSE-2.0.txt) を参照してください。

本パッケージには、以下のプロジェクトに由来するデータが含まれています。帰属情報は [NOTICE](./NOTICE) ファイルに、各ライセンスの原文は [licenses/](./licenses/) ディレクトリにそれぞれ格納しています。

### mecab-ipadic-NEologd

- 著作権: Copyright (C) 2015-2019 Toshinori Sato (@overlast)
- ライセンス: Apache License, Version 2.0
- リポジトリ: https://github.com/neologd/mecab-ipadic-neologd

NEologd の辞書データには、株式会社はてな（はてなキーワード一覧）、日本郵便株式会社（郵便番号データ）、スナフキん氏（日本全国駅名一覧）、工藤拓氏（人名エントリデータ）に由来するエントリが含まれています。詳細は NOTICE ファイルを参照してください。

### mecab-ipadic (IPAdic)

- 著作権: Copyright 2000-2003 Nara Institute of Science and Technology
- ライセンス: NAIST-2003 (BSD系)
- 辞書エントリの多くは ICOT Free Software に由来

### kagome-dict

- 著作権: Copyright 2014-2023 ikawaha
- ライセンス: Apache License, Version 2.0
- リポジトリ: https://github.com/ikawaha/kagome-dict (v1.0.8)

### 変更点

元の mecab-ipadic-NEologd に対して、以下の変更を行っています:

- kagome で読み込み可能な辞書バイナリ形式にコンパイル

## 免責事項

本辞書データは無保証で提供されます。利用によって生じたいかなる損害についても、頒布者は責任を負いません。詳細は各ライセンスの免責条項を参照してください。

## 謝辞

- [mecab-ipadic-NEologd](https://github.com/neologd/mecab-ipadic-neologd) — Toshinori Sato氏 (https://x.com/NEologdOfficial)
- [kagome](https://github.com/ikawaha/kagome) — ikawaha氏 (https://x.com/ikawaha)
- [MeCab](https://taku910.github.io/mecab/) — 工藤拓氏
- [IPAdic](https://github.com/taku910/mecab/tree/master/mecab-ipadic) — 奈良先端科学技術大学院大学 (NAIST) 自然言語処理学講座 (松本研究室)
