# 『鳥の言葉』第三写本候補調査

調査日：2026年12月14日  
状態：所蔵・年代・公開画像・IIIFの一次確認済み。第三証人への正式採用前に、冒頭本文の画像照合と個別利用条件の最終確認を行う。

## 1. 調査目的

Persan 348の転写範囲を増やす作業と並行して、第三の独立した写本証人を探す。候補は次の基準で比較した。

1. 『鳥の言葉』（*Manṭiq al-ṭayr*）本文を含むこと。
2. 写本全体または冒頭部の高解像度画像がオンラインで閲覧できること。
3. IIIF ManifestとImage APIを利用できること。
4. Persan 348の冒頭42対句との対応箇所を確認できる可能性が高いこと。
5. 年代・地域・本文系統の比較に学術的な意味があること。
6. 出典と画像利用条件を公開成果物に明記できること。

## 2. 結論

### 暫定第一候補：Staatsbibliothek zu Berlin, Ms. or. oct. 268

- 860 AH／1456年、198葉、1頁12行・二欄、ナスターリーク体、彩色挿絵13点。
- 西イランで書写された可能性があり、16世紀前半にイスタンブルで修復・再装丁されたと説明されている。
- Persan 348（1492年）より36年早く、15世紀写本間の本文比較ができる。
- 全407 Canvasを含むIIIF Presentation API 2 Manifestと、各頁のIIIF Image APIサービスが実際に応答する。
- 冒頭装飾頁はf. 1v–2rとしてManifestのRangeに記録されている。

採用を勧める主な理由は、単に画像が使えるからではない。既存のPersan 348と近い時代に属しながら、より早い1456年の証人であり、本文差・配列差・後世の修復やオスマン語グロスを区別して記述する練習になるためである。第三証人を追加することで、二写本の一対一比較から、三証人の異読を同じ座位で管理するTEI設計へ進める。

未確認事項：

- 現行のPersan 348第1〜42対句が、ベルリン写本のどのCanvas・行に対応するかを画像上で確定する。
- ManifestとMETSには明示的なライセンスURIがない。SBBの一般方針では1920年以前の資料を原則Public Domain Mark 1.0としているが、個別資料の権利表示が優先される。正式公開前に資料画面の権利欄または所蔵館への照会で確定する。それまでは画像をリポジトリへ複製せず、IIIF URI参照と出典表示に限定する。

公式・一次資料：

- [SBBデジタル閲覧画面](https://digital.staatsbibliothek-berlin.de/werkansicht/?PPN=PPN616608314)
- [IIIF Manifest](https://content.staatsbibliothek-berlin.de/dc/PPN616608314/manifest)
- [SBBのIIIFと利用条件の説明](https://lab.sbb.berlin/dc/)
- [CSMCによる写本解説](https://www.csmc.uni-hamburg.de/publications/aom/mom/41-en.html)

### 第二候補：British Library EAP1326/1/55（Kokand Literary Museum, KP7346）

- 19世紀、中央アジア、67画像、ナスターリーク系書体。
- 2022年にデジタル化され、IIIF Presentation API 3 ManifestとImage API 2を利用できる。
- 画像はCC BY-NC 4.0。非商用研究成果では利用しやすいが、ライセンスの非商用条件を明記する必要がある。
- Canvas 1〜8を目視し、本文画像が十分な解像度で提供されることを確認した。

この写本は年代が遅いため、15世紀写本間の比較を優先する現在の研究目的では第二候補とする。一方、中央アジアにおける後期伝承、綴り・分かち書き・本文配列の変化を調べる段階では価値が高い。カタログ上は『鳥の言葉』とされるが、既存42対句との正確な対応位置はまだ確定していない。

公式資料：

- [EAP資料ページ](https://eap.bl.uk/archive-file/EAP1326-1-55)
- [IIIF Manifest](https://eap.bl.uk/archive-file/EAP1326-1-55/manifest)
- [British Library Archives and Manuscripts Catalogue](https://searcharchives.bl.uk/catalog/040-004325286)
- [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

## 3. その他の候補

| 候補 | 年代・範囲 | オンライン画像・IIIF | 現段階の判断 |
|---|---|---|---|
| Bodleian Library, MS Elliott 246 | 1493年、172葉以上 | 個別図版は確認できるが、全冊IIIFを確認できなかった | 本文系統上は有力。全冊デジタル化状況を継続調査 |
| BnF Persan 318 | 15世紀後半、160葉、挿絵2点 | 文献と目録記述は確認。Gallica全冊IIIFは未確認 | Persan 348と同時代の比較候補だが、公開画像の確保が先 |
| British Library Or 12003 | 1444–45年、54葉 | 現在の目録ではデジタル画像なし | 年代は非常に有力だが、遠隔実装には使えない |
| British Library Add MS 7735 | 15世紀末〜16世紀初頭、208葉 | 旧デジタル画像は現在利用不可 | 公開復旧時に再評価 |
| Metropolitan Museum of Art, 63.210 | 1487年、現存約66葉 | 多数の個別オブジェクト画像あり。全冊を一つにしたManifestは未確認 | 美術史的重要性は高いが、冒頭本文の連続比較には不向き |

主要な確認資料：

- [Kamada 2010：写本一覧を含む論文](https://www.jstage.jst.go.jp/article/orient/45/0/45_129/_pdf/-char/en)
- [British Library Or 12003](https://searcharchives.bl.uk/catalog/032-004343210)
- [British Library Add MS 7735](https://searcharchives.bl.uk/catalog/032-002559771)
- [Metropolitan Museum of Artの1487年写本解説](https://www.metmuseum.org/essays/the-mantiq-al-tair-language-of-the-birds-of-1487)

## 4. 次の実装手順

1. ベルリン写本のf. 1v以降を画像で確認し、Persan 348の`0001a`「آفرین جان آفرین پاک را」に対応する行を特定する。
2. 最初は9対句・18半句だけを独立転写し、Persan 348やFSC-MS-28の本文をコピーしない。
3. 研究者が読みに加えて、右欄・左欄の対応、行順、補修・後筆・オスマン語グロスを確認する。
4. TEIに第三の`witness`と`msDesc`を追加し、同じ座位に三つの`rdg`を保持できるようにする。
5. ベルリン用の`surface`・`zone`とIIIF AnnotationPageを生成し、三写本比較表示を追加する。
6. 権利表示が確定するまではIIIF画像を複製せず、Manifest・Canvas・Image API URIだけを参照する。

## 5. 研究者とAIの分担

AIが担当できる作業：Manifest解析、Canvas候補抽出、画像領域候補、転写候補、TEI・IIIF生成、三証人比較テスト、出典一覧の更新。

研究者本人が判断する作業：同一詩節の対応、写本の読み、異読か誤写かの評価、後筆・グロス・補修の区別、第三証人としての正式採用、画像利用条件の最終判断。

