[CSS 限制文本的行数 多出的文字显示成省略号](https://icewing.cc/webkit-line-clamp.html)  
> max-width 會干擾 width: calc(100% - 150px);

[codyhouse](https://codyhouse.co/)  
[morphDropdown](https://codyhouse.co/gem/stripe-navigation/)  帶變形動畫特效的下拉導航菜單特效  


[40多個純CSS繪製的圖形](http://www.codeceo.com/article/40-css-shapes.html)  

1.初學者的理解與定義：div層層嵌套。  
2.中級者的理解與定義：去掉多餘的div，進行簡化。  
3.高手的理解與定義： 最大化的簡化html的結構，然後用css進行設置，減少html與css的契合度。    


div 塊的高度一般不需要設置 (為了自動拓展)  


居中對齊  
`Div{width:800px; height:500px; margin:0 auto}`  


清除浮動， `clear:both`;
>當父包含塊縮成一條時，清除浮動失效，它一般用於緊鄰後面元素的清除浮動  

使用`overflow:hidden;` 

對於父元素的影響清除：
`width:100%;overflow:hidden;`

對於自己臨近的清除：
`clear：both;`

`text-indent`  
文本縮進。控制水平方向的移動。也是結構與表現分離的一種方法。



Q: 背景高度沒有跟著文字高度變化，以致於看似被截掉  
A: CSS `overflow: auto;`  