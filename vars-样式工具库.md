常用 Less 样式工具类，该文件中的工具每次使用的时候，都需要进行引入。
这个工具库里面包含了一些，常用样式的封装。例如：按钮悬浮样式、动画。
### 引入
在每一个需要使用的文件，都需要进行重新引入
```Less
@import "phui/lib/style/vars.less";
```
### 函数说明
* `btn(@bgColor: #5092B4)`
我们在定义按钮样式的时候，需要考虑按钮默认的样式、按钮点击态样式。通过该函数可以定义按钮默认态、点击态的时候的背景颜色。
* `keyframes(@name, @frames)`
每次我们在写动画的时候，都需要针对不同的浏览器器写前缀兼容，例如：-webkit、-moz。通过该函数可以同时生成针对所有浏览器的动画样式。不过这个基本很少使用了，因为在配置了 postcss 后，webpack 会自动进行添加。这里只是留着，作为一个备用。
```Less
.keyframes(.ease-in, {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}) // 针对所有浏览器的 keyframes 定义

// 当然如果只想定义针对某一个浏览器的样式，可以使用一下的函数：
.defKeyframes() // 默认不加前缀的动画定义
.mozKeyframes()
.webkitKeyframes()
```