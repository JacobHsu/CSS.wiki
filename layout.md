[學習 CSS 版面配置](http://zh-tw.learnlayout.com/position.html)  

`absolute` 元素的定位是在他所處上層容器的相對位置。  
只有套用 `position: static` 的元素屬於「不會被特別定位」的元素，套用 `static` 以外的屬性值都算是「可以被定位」的元素。  
`float` 可用於實現文繞圖  

「媒體查詢(media queries)」是完成「響應式設計（Responsive Design」最強大的工具。
讓我們使用百分比寬度來做版面配置。`@media screen and (min-width:600px) {`  
還可以使用 `meta viewport` 讓你的版面配置在行動裝置的瀏覽器上呈現得更完美。  

常使用 `float` 來做流動式的自動排版，你可以選擇 `display: inline-block` 來實作
新的標準，你需要使用前綴 `-moz-` `-webkit-`  
使用 `Flexbox` 配置居中的版面  

理解`flex display`是使用`Flexbox`的一個開始。
`Flex项目`在`Flex容器`内不换行排列。  `nowrap`  