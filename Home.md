10步掌握CSS定位: [position static relative absolute float](http://www.see-design.com.tw/i/css_position.html)  

`Selectors` are at the heart of CSS.  

![ CSS box model](https://s3.amazonaws.com/codecademy-content/courses/make-a-website/img/box-model.svg)  

盒子模型  
邊框(border)  
外邊距(margin)  
內邊距(padding)  
盒子內容(content) 

從第一層到第五層依次為：`border、content+padding、background-image、background-color、margin`  
自動居中一列佈局需要設置 margin 左右值設置為 auto，而且一定要設置width為一個定值  
`margin:10px auto; width:80%;`  
![ block vs inline](https://s3.amazonaws.com/codecademy-content/courses/make-a-website/img/block-inline.svg)


當一個元素設置絕對定位，沒有設置寬度時，元素的寬度根據內容進行調節  

橫向兩列佈局
使用absolute實現橫向兩列佈局
-常用於一列固定寬度，另一列寬度自適應的情況

margin調整兩個模塊的間距
```css
#content {
 position:absolute;
 top:0px;
 margin-left:200px;
}
```

Dev Tools
---

[dabblet](http://dabblet.com/) 


CSS Filters濾鏡
---
grayscale灰階  
sepia懷舊  
saturate飽和  
hue-rotate色相旋轉 
invert負片  
opacity不透明  
brightness亮度  
contrast對比  
blur模糊  
drop-shadow下拉陰影  

`sepia()`, which gives the image a de-saturated orange-yellow tint  
`saturate()` filter to increase the saturation of every pixel.  


Samples
---

[folded-corner] (http://dabblet.com/gist/83b4d6bc907aa5ab576a)  
[folded-corner-realistic] (http://dabblet.com/gist/bc32dc20adea2261c731)  


內邊距值 `padding`  
右外邊距 `margin-right`  