## 關於 epub
epub 是由國際數位出版論壇 (International Digital Publishing Forum, IDPF) 所提出的電子書格式，以 XML 為基礎，讓電子書的內容可以像網頁般在不同的電子閱讀設備以最適於閱讀的方式呈現。
> epub 強調同一內容在不同閱讀器的共通性，捨棄紙本書的設計與模樣，在不同閱讀器上正確呈現內容。

***

## epub 的架構
epub 主要由 OCF、OPS、OPF 三個規範組成
* OCF (Open Container Format) - 以 zip 封裝所有檔案，完成一個 epub 容器。
* OPF (Open Packaging Format) - 以 xml 描述 epub 的檔案結構，將各種元件連結在一起。 
* OPS (Open Publication Structure) - 以 xhtml、css... 建構電子書內容，確保內容一致性。
> 先有最底層的 OPS 內容，接著再透過 OPF 提供導覽和目錄，最後由 OCF 進行封裝，完成一個 epub 檔。

一個 epub 須包含幾個特定的目錄及檔案，並受到嚴格的規範：
```
META-INF/
  container.xml
OEBPS/
  content.opf
  toc.ncx
  xxx.xhtml
mimetype
```
> 在一些開發工具中，會將 OPF 和 OPS 合併為一個 `OEBPS/` (Open eBook Publication Structure) 目錄，此並非必要規範。

***

## The mimetype file
用來宣告電子書檔案類型，內容僅有一行 `application/epub+zip` ，不能含有其他空白行。

***

## META-INF/container.xml
打開電子書時閱讀軟體優先讀取的檔案，由這隻檔案指向電子書的 metadata 位置。
* 查看 [`container.xml`](/air790725/epub_example/wiki/container.xml) 說明

***

## OEBPS/content.opf
opf (Open Packaging Format) 為電子書必要檔案，檔名雖可更改，但一般命名為 `content.opf`，負責指出電子書內容的資源，如 xhtml 、image 等，也指向其他 metadata。
* 查看 [`content.opf`](/air790725/epub_example/wiki/content.opf) 說明

***

## OEBPS/toc.ncx
除了 opf 已經定義了一部分，epub 還借用 DAISY 的 NCX (Navigation Center eXtended) 定義書籍內容的目錄表格。
* 查看 [`toc.ncx`](/air790725/epub_example/wiki/toc.ncx) 說明

***

## OEBPS/xxx.xhtml
編輯電子書內容的檔案，epub 雖沒有對 xhtml 有特定的規範，但仍有一些建議的結構及注意事項。
* 查看 [`xxx.xhtml`](/air790725/epub_example/wiki/xxx.xhtml) 說明

***

## 發佈 epub
發佈電子書時，可透過 zip 指令來封裝 epub
> mimetype 必須為 zip 內的第一個檔案，且本身不可被壓縮。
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