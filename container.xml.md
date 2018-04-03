`container.xml` 為閱讀軟體優先讀取的檔案，由此指向電子書的 opf 檔案。

檔案內容如下：
```xml
<?xml version="1.0"?>
<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
  <rootfiles>
    <rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml" />
  </rootfiles>
</container>
```
`full-path` 是唯一可能變動的值，視 `content.opf` 位置而異，通常建議放在 `OEBPS/` 目錄下。
> 要注意的是：full-path 路徑是相對於電子書專案頂層，而非相對於 META-INF 目錄。

除了 container.xml 以外，META-INF 也可以包含其他檔案，允許電子書支援更多項目，例如：
```
manifest.xml    // 文件列表
metadata.xml    // 後設資料
signatures.xml  // 數位簽章
encryption.xml  // 加密 
rights.xml      // 數位版權管理 (DRM)
```