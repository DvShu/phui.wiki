在 `App.vue` 中引入。
```JavaScript
@import "phui/lib/style/reset.less";
```
重置的样式包括
```Less
/** 初始化 **/
body,ul,ol,p{margin: 0; padding: 0; -webkit-tap-highlight-color:rgba(0,0,0,0);}
img{display: inline-block; border: none; vertical-align: top;}
ul, ol { list-style: none; }
table{width:100%;border-collapse: collapse; border-spacing: 0;}
p{padding: 7px 0;line-height: 1;}
button,input,select,textarea{font-size: 100%; }
input,button,textarea,select,optgroup,option{font-family: inherit; font-size: inherit; font-style: inherit; font-weight: inherit;vertical-align: middle}
div{box-sizing: border-box;}
a{ text-decoration:none; }

/** 初始化全局标签 **/
body{font: 14px/1.2 'PingFang SC', Helvetica, 'STHeiti STXihei', 'Microsoft YaHei', Tohoma, Arial, sans-serif;}
html, body { height: 100%; }
```