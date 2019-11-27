收集整理一些小巧的平时工作中的 `Vue` 组件，大部分都是移动端组件。对于一些比较大的组件，推荐使用其余组件库，比如：[Element](https://element.eleme.cn/#/zh-CN)、[iView](https://www.iviewui.com/)、[Vant](https://youzan.github.io/vant/#/zh-CN/intro)、[mand-mobile](https://didi.github.io/mand-mobile/#/zh-CN/home)。
### 安装
```
yarn add phui
yarn add babel-plugin-import --dev
```
### 配置按需引入
修改 `babel.config.js` ，添加 `plugins`
```JavaScript
[
  'import',
  {
    'libraryName': 'phui',
    'style': false
  }
]
```
修改后的 `babel.config.js` 的完整的代码是类似于下面这样的：
```JavaScript
module.exports = {
  presets: [
    '@vue/app'
  ],
  plugins: [
    [
      'import',
      {
        'libraryName': 'phui',
        'style': false
      }
    ]
  ]
}
```
### 按需引入
```JavaScript
import { DatePicker, DateTool, Message, Validator, Toast, ProgressBar, LoadMore } from 'phui'

Vue.component('ph-date-picker', DatePicker)
Vue.component('ph-load-more', LoadMore)
Vue.prototype.$message = Message
Vue.prototype.$toast = Toast
```
> 备注说明：
> 1. 当前功能都只是平时需要的功能，没有做更多的扩展，后续需要会根据需求进行相应的扩展。
> 2. 所有的代码都是没有经过 `babel` 编译的，需要在最终 `build` 的时候进行统一编译。
> 3. 需要借助 [babel-plugin-import](https://github.com/ant-design/babel-plugin-import) 实现按需引入。
> 4. 整个模块的样式使用 `less` 作为样式开发，所以需要配置 `less` 使用。
> 5. 如果需要引入全局样式，则需要单独在 `App.vue` 中 `style` 的开始位置 `@import 'phui/lib/style/index.less` 来单独引入。