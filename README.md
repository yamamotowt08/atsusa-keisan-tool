# 報告書の厚さ計算ツール

報告書を **印刷する前に**、資料全体の厚さ（mm）と、入るファイルのとじ厚がわかる、ブラウザで動くツールです。

- 用紙 10 枚で **A4 は 1 mm**、Z 折りする **A3 は 3 mm** で計算します
- 資料ごとに **A4 両面・A4 片面・A3 片面・A3 両面** を選べます
- **Word（.docx・.doc）・PDF・DocuWorks（.xdw）** を入れると、ページ数と A3 のページを自動で数えます
- 入るファイルのとじ厚（とじ厚の 10% は空けておく場合）も出します
- **印刷前チェック**：ページ番号の抜け・重複・順番、A4・A3 以外の大きさ（レター・B5 など）を「要確認」、白紙・向きの違うページ・両面印刷で A3 の手前の裏が白紙になる所を「お知らせ」として出します（PDF と、アプリ版の Word。DocuWorks は大きさと向きだけ）
- 「結果をコピー」でメールや打合せ記録に貼れます

## 使い方

次の 2 つの形で使えます。どちらもインストールは要りません。

- **アプリ版（EXE）**：[リリース](https://github.com/yamamotowt08/atsusa-keisan-tool/releases/latest) の `AtsusaKeisanTool.zip` を展開し、`報告書の厚さ計算ツール.exe` をダブルクリックします。
  **パソコンの Word・DocuWorks で開いて数える**ので、A3 のページ数も正確です（Word は 1 ファイル数秒かかります）。DocuWorks のバインダー（.xbd）も入れられます。ネットがなくても動きます。
  動かすには Microsoft Edge WebView2 ランタイム（Windows 10 / 11 にはふつう入っています）と .NET Framework 4.8 が要ります。
- **HTML 版**：Google Chrome か Microsoft Edge で **https://yamamotowt08.github.io/atsusa-keisan-tool/** を開きます。
  リリースの `atsusa-keisan-tool.html` を保存して、ダブルクリックで開いても使えます。

1. Word・PDF・DocuWorks のファイルをツールにドラッグします（いくつでも一度に入れられます）
2. 一覧で、A4・A3 それぞれの「両面／片面」とページ数を確かめます
3. 右側に合計の厚さと、入るファイルのとじ厚が出ます

ファイルはパソコンの中だけで読み、どこにも送りません。

## ページ数の読み方（HTML 版）

アプリ版では、Word は Word で PDF にしてから、DocuWorks は DocuWorks の部品（xdwapi.dll）でページの大きさを読んで数えます。Word・DocuWorks が入っていないパソコンでは、下の HTML 版と同じ読み方になります。

| ファイル | 読み方 |
|---|---|
| PDF | ページごとの大きさで A4・A3 を分けます |
| DocuWorks（.xdw） | ページごとの用紙の大きさを読みます（バインダー .xbd は文書 .xdw にしてから） |
| Word（.docx） | 最後に Word で保存したときのページ数と、節ごとのページ設定（A3 の節）から数えます |
| Word（.doc 旧形式） | 記録されたページ数と、節ごとのページ設定から数えます |

Word は「どのページが A3 か」の記録がないため、A4 と A3 が混ざるときの A3 のページ数は目安です（一覧に赤字で出ます）。違っていたら一覧で直してください。
Word（.docx）と PDF の読み込みには、インターネットから部品（cdnjs の PDF.js 3.11.174・JSZip 3.10.1）を読みます。

## 直すとき

元は `src/報告書の厚さ計算ツール.html`（部品は cdnjs から読み込む）です。直したら次のコマンドで、アプリ版（`dist/`）と公開ページ用の `index.html` を作り直します（.NET SDK が必要）。

```
python3 build_app.py
```

アプリ版の中のツールは、`vendor/` の部品（PDF.js 3.11.174・Apache-2.0、JSZip 3.10.1・MIT）を HTML の中に入れたものです。
リリースには `dist/AtsusaKeisanTool.zip`（EXE）と `dist/atsusa-keisan-tool.html`（HTML 版）を付けます。
