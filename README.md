# 関東大震災復興区画整理事業区域（東京市・横浜市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1923-great-kanto-eq-landreadjustment/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1923-great-kanto-eq-landreadjustment/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

関東大震災からの復興において、特別都市計画法（1923年12月制定）に基づき実施された土地区画整理事業の施行地区を図示したデータです。

東京市は全65地区（3,098ha。内務省施行15地区・東京市長施行50地区）、横浜市は全13地区（345ha。内務省施行6地区・横浜市長施行7地区）に加え、13地区とは別に実施された山下町土地区画整理事業（約13ha）の区域を収録しています。

属性には、各地区の事業前（現形図）と事業後（換地図）の図面を閲覧できるURLを保持しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 関東大震災（1923年） |
| 対象地域 | 東京市、横浜市 |
| 対象時期 | 1923-1930 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 益邑明伸（東京都立大学）、佐々木里菜（東京都立大学）、松澤智佳子（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1923-great-kanto-eq-landreadjustment.gpkg` のレイヤー `tokyo` / `drgis-1923-great-kanto-eq-landreadjustment_tokyo.geojson` | 東京市 | Polygon |
| `drgis-1923-great-kanto-eq-landreadjustment.gpkg` のレイヤー `yokohama` / `drgis-1923-great-kanto-eq-landreadjustment_yokohama.geojson` | 横浜市 | Polygon |
| `drgis-1923-great-kanto-eq-landreadjustment_tokyo_kanchizu.tif` | 東京市の換地図（Cloud Optimized GeoTIFF） | ラスタ |
| `drgis-1923-great-kanto-eq-landreadjustment_yokohama_kanchizu.tif` | 横浜市の換地図（Cloud Optimized GeoTIFF） | ラスタ |

## 元のデータ（出典資料）

- 復興事務局 編『帝都復興事業誌』土地區劃整理篇, 復興事務局, 昭和6年 より「東京土地区画整理図（整理後）」「横浜土地区画整理図（整理後）」（国立国会図書館デジタルコレクション） https://dl.ndl.go.jp/pid/1466027
- 大沢昌玄・岸井隆幸「災害復興土地区画整理事業の施行者に関する基礎的研究」『都市計画論文集』2013年, 48巻3号, pp.711-716 https://doi.org/10.11361/journalcpij.48.711
- 大沢昌玄・伊東孝佑・伊東孝「関東大震災における横浜の復興土地区画整理事業に関する研究」『土木史研究講演集』2014年, Vol.34, pp.1-6 https://www.jsce.or.jp/library/open/proc/maglist2/00902/2014/mg01.htm

## データ作成方法

『帝都復興事業誌』土地區劃整理篇の「土地区画整理図（整理後）」をジオリファレンスしたラスタデータ（換地図GeoTIFF）をもとに、事業地区の範囲をトレースして作成した。

横浜市については、大沢・伊東・伊東（2014）にもとづき、13地区とは別に実施された山下町復興土地区画整理事業の区域を追加した。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含む。面積はトレースしたポリゴンから計算したもので、事業面積とは一致しない。

図面からどの地区に帰属しているかが不明なエリアは、地区番号を 99、地区名を「不明」とした。

飛び地のある地区は複数のポリゴンに分かれているため、地物数（東京市69件・横浜市21件）は地区数と一致しない。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `City` | 文字列 | 自治体（"Tokyo" / "Yokohama"） |
| `Number` | 整数 | 地区番号（第一地区は 1、山下町地区は 14、帰属不明は 99） |
| `Name` | 文字列 | 事業地区名（例：第一地区、山下町地区） |
| `genkeizu` | URL | 事業前の図面（現形図）を閲覧できるURL。東京市は国立国会図書館デジタルコレクション |
| `kanchi` | URL | 事業後（換地後）の図面を閲覧できるURL。東京市は国立国会図書館デジタルコレクション、横浜市は横浜市ウェブサイト |
| `bikou` | 文字列 | 図面へのURLに関するメモ |

## 関連情報

- 地図：[地図と振り返る関東大震災100年](https://experience.arcgis.com/experience/b200443172c240b1b14bac79fb8e386b)
- 文献：益邑明伸（2023）日本建築学会大会 学術講演梗概集, pp.34-37

## 引用

出典として「災害復興に関するGISデータアーカイブ」データと記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
