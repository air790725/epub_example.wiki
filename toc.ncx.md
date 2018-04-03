## NCX table of contents
僅管 opf 文件已經定義了一部分，但 epub 還借用了 DAISY 的 NCX DTD。NCX 定義了書籍內容的目錄表格，在複雜的書籍目錄中，它通常是分層的章節和區域，類似巢狀結構。
> DAISY 是個財團，為那些通常因視覺障礙或無法操作印刷品而無法閱讀傳統書籍的讀者發展資料格式
```xml
<?xml version='1.0' encoding='utf-8'?>
<!DOCTYPE ncx PUBLIC "-//NISO//DTD ncx 2005-1//EN" "http://www.daisy.org/z3986/2005/ncx-2005-1.dtd">
<ncx xmlns="http://www.daisy.org/z3986/2005/ncx/" version="2005-1">
  <head>
    <meta name="dtb:uid" content="urn:uuid:123-456-789"/>
    <meta name="dtb:depth" content="1"/>
    <meta name="dtb:totalPageCount" content="0"/>
    <meta name="dtb:maxPageNumber" content="0"/>
  </head>
  <docTitle>
    <text>BOOK TITLE</text>
  </docTitle>
  <navMap>
    <navPoint id="navpoint-1" playOrder="1">
      <navLabel>
        <text>Book cover</text>
      </navLabel>
      <content src="cover.xhtml"/>
    </navPoint>
    <navPoint id="navpoint-2" playOrder="2">
      <navLabel>
        <text>Contents</text>
      </navLabel>
      <content src="content.xhtml"/>
    </navPoint>
  </navMap>
</ncx>
```

### NCX metadata
DTD 需要在 NCX `<head>` 標籤裡包含 4 個 meta 元素 
* uid: 電子書的唯一ID，應與 opf 檔案中的 dc:identifier 一致
* depth: 反應目錄表格中的分層層級 (level)
* totalPageCount & maxPageNumber: 只應用於紙本書，因此可設為 0 

### docTitle
docTitle 中 `<text>` 的標籤內容應與 opf 檔案中的 `dc:title` 一致
  
### NCX navMap
NCX 與 opf spine 皆描述了電子書文件的內容與順序，較好解釋兩者差異的方式是與紙本書類比：
* opf spine 描述了書的各區塊如何實際地綁在一起，例如將第一章與第二章綁定，那個在第一章的最後一頁即可接續閱讀第二張的第一頁
* NCX 則描述書的目錄表格，如各章節目錄、圖目錄、表目錄⋯⋯等。
> NCX 通常包含更多的 navPoint 元素，超過 opf spine 中有的 itemref 元素；opf spine 中的所有 item 會出現在 NCX 中，但 NCX 可以比 opf spine 更細。

navMap 是 NCX 檔案中最重要的部分，它包含了一個或多個 navPoint 元素。每個 navPoint 元素必包含以下要素：
* playOrder 屬性：文件的閱讀順序
* navLabel/text 元素：文件的標題，一般是章節標題或編號，如第一章⋯⋯等。
* content 元素：`src` 屬性指向文件內容(必須在 opf manifest 中宣告)
* 其他一個或多個 navPoint 子元素：即多層的巢狀結構