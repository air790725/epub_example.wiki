opf 為 epub 必要檔案，檔名雖可更改，但普遍命名為 `content.opf`，負責指出電子書內容的檔案位置，如 xhtml 檔、image 檔等，也指向其他 metadata 檔案 (如 Navigation Center eXtended, NCX)。

內容大致如下：
```xml
<?xml version='1.0' encoding='utf-8'?>
<package xmlns="http://www.idpf.org/2007/opf"
            xmlns:dc="http://purl.org/dc/elements/1.1/"
            unique-identifier="bookid" version="2.0">
  <metadata>
    <dc:title>BOOK TITLE</dc:title>
    <dc:creator>BOOK AUTHOR</dc:creator>
    <dc:identifier id="bookid">urn:uuid:123-456-789</dc:identifier>
    <dc:language>en-US</dc:language>
    <meta name="cover" content="cover-image" />
  </metadata>
  <manifest>
    <item id="cover" href="cover.xhtml" media-type="application/xhtml+xml"/>
    <item id="content" href="content.xhtml" media-type="application/xhtml+xml"/>
    <item id="cover-image" href="images/cover.png" media-type="image/png"/>
    <item id="css" href="stylesheet.css" media-type="text/css"/>
    <item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>
  </manifest>
  <spine toc="ncx">
    <itemref idref="cover" linear="no"/>
    <itemref idref="content"/>
  </spine>
  <guide>
    <reference href="cover.xhtml" type="cover" title="Cover"/>
  </guide>
</package>
```

### opf schemas & namespaces
opf 檔案須使用 `http://www.idpf.org/2007/opf` 作為命名空間，且其 metadata 須在 DCIM (Dublin Core Metadata Initiative) 的命名空間 `http://purl.org/dc/elements/1.1/` 底下

### <metadata>
Dublin Core 定義一組常用的項目來描述多種數位內容 (不屬於 epub 規範)，這些項目可在 opf 中的 `<metadata>` 標籤中被定義：
```xml
...
<metadata>
  <dc:title>BOOK TITLE</dc:title>
  <dc:creator>BOOK AUTHOR</dc:creator>
  <dc:identifier id="bookid">urn:uuid:123-456-789</dc:identifier>
  <meta name="cover" content="cover-image" />
</metadata>
...
```
`title` 與 `identifier` 是必要項目。依 epub 規範，identifier 必須是唯一值，由書籍創造者提供。對出版商來說，一般會使用包含 ISBN 在內的一組字串；而對於其他書籍創造者來說，可考慮使用 URL 或一組隨機產生的 unique user ID (UUID)。要注意的是 `dc:identifier` 的 id 屬性須對應 package 的 `unique-identifier` 屬性。

其他的 metadata 項目如下，可選擇是否增加：
* dc:language
* dc:date
* dc:publisher
* dc:rights (If releasing the work under a Creative Commons license, put the URL for the license here.)

> 加入一個 `name = ”cover”` 的 meta 元素並非 epub 直接規範，但一般建議用這種方式使封面頁較容易被找到。有些 epub 閱讀器喜歡使用圖片為封面頁，但也有部分使用內含圖片的 xhtml。上面的範例直接指向圖片，meta 元素的 content 屬性須和 `manifest` 裡的圖片檔 id 屬性一致。


### `<manifest>`
opf 的 manifest 列出所有在 epub 內容中可被找到的資源(含 metadata)，通常指的就是列出電子書中包含文本內容的 xhtml 加上相關的媒體檔案(例如圖片)。此外 epub 鼓勵透過 css 來編排書籍內容，因此 css 檔案也必須被包含進 manifest 裡。也就是說，所有會進到電子書的檔案都應被列在 manifest 中。
```xml
...
<manifest>
  <item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>
  <item id="cover" href="cover.xhtml" media-type="application/xhtml+xml"/>
  <item id="content" href="content.xhtml" media-type="application/xhtml+xml"/>
  <item id="cover-image" href="images/cover.png" media-type="image/png"/>
  <item id="css" href="stylesheet.css" media-type="text/css"/>
</manifest>
...
```

> 進階的 manifest 範例可能包含更多的 xhtml、css 、image 等，無論如何，最後都要記得加入 `toc.ncx`。另外要注意的是：所有項目都有個適當的 media-type，這個值是必要的，且 xhtml 的 media-type 必須為 `application/xhtml+xml`。

epub 支援四種核心的影像格式：
* jpeg
* png
* gif
* svg

### `<spine>`
manifest 已經告訴閱讀器哪些檔案是電子書的內容，接著再透過 spine 告訴閱讀器這些內容的讀取順序(即閱讀順序)
```xml
...
<spine toc="ncx">
  <itemref idref="cover" linear="no"/>
  <itemref idref="content"/>
</spine>
...
```
* 每個 `itemref` 元素都有一個必要的 `idref` 屬性，必須與 manifest 中 item 的 id 屬性一致。
* spine 的 `toc` 屬性是必須的，它參考 manifest 中指向 ncx 檔案的 item 的 id 屬性。
* linear 屬性指出該 item 是否被視為閱讀順序的一部分。建議封面頁定義為 `linear = “no”`，這樣閱讀時，便不需從封面頁開始翻頁。

### `<guide>`
opf 的最後一部分是 guide，雖然非必要，但建議加入。
```xml
...
<guide>
  <reference href="cover.xhtml" type="cover" title="Cover"/>
</guide>
...
```
guide 是一個提供語意資訊給 epub 閱讀系統的管道，底下是一些允許在 opf guide 中列出的部分項目：
* cover: The book cover
* title-page: A page with author and publisher information
* toc: The table of contents