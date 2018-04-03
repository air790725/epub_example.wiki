一個基本的 epub 須包含幾個特定的目錄及檔案，檔名與檔案位置皆受到嚴格規範：
```
META-INF/
  container.xml
OEBPS/
  content.opf
  toc.ncx
  xxx.xhtml
mimetype
```
> OEBPS (Open eBook Publication Structure) 目錄並非必要規範，但一般建議這麼做：將與電子書內容相關的檔案 (如 xhtml, css, images...) 放入 `OEBPS/` 中。


***


## The mimetype file
宣告電子書檔案類型，內容僅一行 `application/epub+zip` ，不能含有其他空白行

***

## META-INF/container.xml
打開電子書時閱讀軟體優先讀取的檔案，由這隻檔案指向電子書的 metadata 位置。
* 查看 [`container.xml`]() 說明

***

## OEBPS/content.opf
opf (Open Packaging Format) 為 epub 必要檔案，檔名雖可更改，但一般命名為 `content.opf`，負責指出電子書內容的檔案位置，如 xhtml 檔、image 檔等，也指向其他 metadata 檔案。
* 查看 [`content.opf`]() 說明

***

## OEBPS/toc.ncx
僅管 opf 文件已經定義了一部分，但 epub 還借用了 DAISY 的 NCX (Navigation Center eXtended) 定義書籍內容的目錄表格。
* 查看 [`toc.ncx`]() 說明

***

## OEBPS/xxx.xhtml
編輯電子書內容的地方，epub 雖沒有對 xhtml 特定的規範，但仍有建議的結構及注意事項。
* 查看 [`xxx.xhtml`]() 說明

***

## 發佈 epub
發佈 epub 時，整個專案目錄會封裝成一個 .zip 檔，mimetype 必須為 .zip 內的第一個檔案，且本身不可被壓縮。我們可以透過指令封裝 epub
```
zip -0 -X xxx.epub mimetype
zip -9 -r xxx.epub */
```
參數說明：
```
-0~9  // 壓縮級別：數字越大，壓縮率越高
-X    // 不保存額外的文件屬性
-r    // 將指定目錄下的所有文件和子目錄一併處理
```