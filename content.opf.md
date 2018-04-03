opf (Open Packaging Format) 為電子書必要檔案，檔名雖可更改，但普遍命名為 `content.opf`，負責指出電子書內容的資源，如 xhtml, image 等，也指向其他 metadata  (如 Navigation Center eXtended, NCX)。

內容大致如下：
```xml
<?xml version='1.0' encoding='utf-8'?>
<package xmlns="http://www.idpf.org/2007/opf" xmlns:dc="http://purl.org/dc/elements/1.1/" unique-identifier="bookid" version="2.0">
    <metadata>
        <dc:title>Title</dc:title>
        <dc:creator>author</dc:creator>
        <dc:publisher>Publisher</dc:publisher>
        <dc:date>2018-04-01</dc:date>
        <dc:identifier id="bookid">urn:uuid:123-456-789</dc:identifier>
        <dc:language>en-US</dc:language>
        <meta name="cover" content="img" />
    </metadata>
    <manifest>
        <item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>
        <item id="cover" href="cover.xhtml" media-type="application/xhtml+xml"/>
        <item id="ch1" href="ch1.xhtml"  media-type="application/xhtml+xml"/>
        <item id="ch2" href="ch2.xhtml"  media-type="application/xhtml+xml"/>
        <item id="ch3" href="ch3.xhtml"  media-type="application/xhtml+xml"/>
        <item id="css" href="css/example.css" media-type="text/css"/>
        <item id="img" href="image/cover.png" media-type="image/png"/>
    </manifest>
    <spine toc="ncx">
        <itemref idref="cover" linear="no"/>
        <itemref idref="ch1"/>
        <itemref idref="ch2"/>
        <itemref idref="ch3"/>
    </spine>
    <guide>
        <reference href="cover.xhtml" type="cover" title="Cover"/>
    </guide>
</package>
```
### opf schemas & namespaces
opf 須使用 `http://www.idpf.org/2007/opf` 為命名空間，且其 metadata 須在 DCIM (Dublin Core Metadata Initiative) 的命名空間 `http://purl.org/dc/elements/1.1/` 底下

## \<metadata\>
Dublin Core 定義一組常用的項目來描述多種數位內容 (不屬於 epub 規範)，這些項目可在 opf 中的 `<metadata>` 中被定義：
```xml
...
<metadata>
    <dc:title>Title</dc:title>
    <dc:identifier id="bookid">urn:uuid:123-456-789</dc:identifier>
    <dc:language>en-US</dc:language>
    <meta name="cover" content="img" />
</metadata>
...
```
`title` 與 `identifier` 是必要項目。依 epub 規範：identifier 必須是唯一值，由書籍創造者提供。對出版商來說，一般會使用包含 ISBN 在內的一組字串；而對於其他書籍創造者來說，可考慮使用 URL 或一組隨機產生的 unique user ID (UUID)。
> 注意：dc:identifier 的 `id` 須對應 \<package\> 的 `unique-identifier`。

其他可選擇加入的 metadata 如下：
* dc:language
* dc:date
* dc:publisher
* dc:rights (If releasing the work under a Creative Commons license, put the URL for the license here.)
> 加入一個 `name = ”cover”` 的 \<meta\> 並非 epub 規範，但建議用這種方式使封面頁較容易被找到。
>> 有些電子書閱讀器喜歡用圖片為封面，但也有些使用含圖片的 xhtml。上面的範例直接指向圖片，\<meta\> 的 content 須和 
<manifest\> 中封面圖檔的 id 一致。


## \<manifest\>
\<manifest\> 負責列出所有在電子書專案中資源的位置 (如 xhtml, css, image, metadata...等)。
> 以本範例來說，電子書包含一個封面頁及三個章節，各使用一個 xhtml，另外還有一個封面圖檔以及一個 css 樣式檔
```xml
...
<manifest>
    <item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>
    <item id="cover" href="cover.xhtml" media-type="application/xhtml+xml"/>
    <item id="ch1" href="ch1.xhtml"  media-type="application/xhtml+xml"/>
    <item id="ch2" href="ch2.xhtml"  media-type="application/xhtml+xml"/>
    <item id="ch3" href="ch3.xhtml"  media-type="application/xhtml+xml"/>
    <item id="css" href="css/example.css" media-type="text/css"/>
    <item id="img" href="image/cover.png" media-type="image/png"/>
</manifest>
...
```

> 進階的 manifest 範例可能有更多的 xhtml、css 、image，無論多少檔案，記得一定要記得加入 `toc.ncx`。
>> 注意：所有項目都有個適當的 media-type，這個值是必要的，且 xhtml 的 media-type 必須為 `application/xhtml+xml`。

* epub 支援四種核心的影像格式：jpeg、png、gif、svg

## \<spine\>
\<manifest\> 已經告訴閱讀器哪些是電子書的內容，接著再透過 \<spine\> 告訴閱讀器這些內容的讀取順序 (即閱讀順序)
```xml
...
<spine toc="ncx">
    <itemref idref="cover" linear="no"/>
    <itemref idref="ch1"/>
    <itemref idref="ch2"/>
    <itemref idref="ch3"/>
</spine>
...
```
* 每個 \<itemref\> 都有一個必要的 `idref` 屬性，必須與 \<manifest\> 中 \<item\> 的 `id` 屬性一致。
* \<spine\> 的 `toc` 屬性是必須的，必須與 \<manifest\> 中指向 `toc.ncx` 的 \<item\> 的 id 屬性一致。
* linear 指出該 \<item\> 是否被視為閱讀順序的一部分。建議將封面定義為 `linear = “no”`，這樣閱讀時便不用再從封面開始翻頁。

## \<guide\>
最後一部分是 guide，雖然非必要，但建議加入。
```xml
...
<guide>
  <reference href="cover.xhtml" type="cover" title="Cover"/>
</guide>
...
```
guide 是一個提供語意資訊給閱讀系統的管道，底下是一些允許在 \<guide\> 中列出的項目：
* cover: The book cover
* title-page: A page with author and publisher information
* toc: The table of contents