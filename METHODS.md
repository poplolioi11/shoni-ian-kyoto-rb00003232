# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、53 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。保留本面漢字、片假名、可辨墨圈、旁訓、藏印、疏列藥名與量字。淡墨反向透字先與背面核對，卷末第52幅所透的題記留在第51幅本面。

本機古籍 OCR 在 53 幅中為 52 幅提供候選，空白封底未產生候選。正文、短藥目、旁訓及透墨辨識逐幅回到館方影像，依原書分欄。逐幅評估本面筆跡、可辨旁訓及墨記及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 53 canvases were inspected against the source images with AI assistance. Local historical OCR provided candidates for 52 of 53 canvases. The uninscribed back cover returned no candidate. All canvases were visually reviewed to distinguish body text, short lists, glosses and show-through. The transcription retains mixed kanji and katakana, visible source circles, glosses, seals and short columns with ingredients and measures. Show-through was compared with the opposite face. The colophon visible through the last flyleaf is transcribed once on its own face. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003232) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003232/manifest.json)
