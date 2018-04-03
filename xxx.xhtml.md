## Adding the final content
epub 對於內容並沒有特定的規範，但仍建議採用以下結構：
```
OEBPS/
  images/     在 OEBPS 目錄底下建立 image 目錄，放置所有圖片檔案
  css/        在 OEBPS 目錄底下建立 css 目錄，放置所有 css 檔
  js/         在 OEBPS 目錄底下建立 js 目錄，放置所有 js 檔（一般來說用不到）
  xxx.xhtml   實際編輯電子書內容的地方
```

### XHTML and CSS in an epub book
底下是一個 epub 內容頁的範例（透過此範例可產生一個封面頁）
```xml
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <title>BOOK TITLE</title>
    <link type="text/css" rel="stylesheet" href="stylesheet.css" />
  </head>
  <body>
    <h1>BOOK TITLE</h1>
    <div><img src="images/cover.png" alt="cover page"/></div>
  </body>
</html>
```

#### XHTML 內容遵循幾條規則，可能與一般網頁開發不同：
* `img` 元素只能參考專案資料夾的 local 圖檔，無法從外部網站參考
* epub 支援 css 但仍有些微差異(雖然不影響常用的 style)
* epub 未強制要求閱讀器支援 javascript，因此應盡量避免使用 script 區域