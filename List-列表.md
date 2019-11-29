List 列表包含瀑布流加载以及图片懒加载两个模块。
### 引入
```JavaScript
import Vue from 'vue'
import { List } from 'phui'

Vue.component('ph-list', List)
```
## 瀑布流加载
### 介绍
瀑布流滚动加载，用于展示长列表，当列表即将滚动到底部时，会触发事件并加载更多列表项。
### 基础使用
List 组件通过 `loading` 和 `finished` 两个变量控制加载状态，当组件滚动到底部时，会触发 `load` 事件并将 `loading` 设置成 `true` 。此时可以发起异步操作并更新数据，数据更新完毕后，将 `loading` 设置成 `false` 即可。若数据已全部加载完毕，则直接将 `finished` 设置成 `true` 即可。
```JavaScript
<ph-list
  :loading.sync="loading"
  :finished="finished"
  @load="load"
>
  <p
    v-for="(item, i) in list"
    :key="i"
  >
    {{ item }}
  </p>
</ph-list>

export default {
  name: 'TestList',
  data () {
    return {
      loading: false,
      finished: false,
      list: []
    }
  },
  methods: {
    load () {
      // 异步更新数据
      setTimeout(() => {
        for (let i = 0; i < 10; i++) {
          this.list.push(this.list.length + 1);
        }
        // 加载状态结束
        this.loading = false;

        // 数据全部加载完成
        if (this.list.length >= 40) {
          this.finished = true;
        }
      }, 1500);
    }
  }
}
```
## 图片懒加载
提供了一个始终加载当前屏图片的高性能方案；默认情况下是不会进行图片懒加载的，要支持图片懒加载，必须配置 `isLazyimg` 属性为 `true`，同时在渲染图片的时候不能给列表中的 `img` 元素赋值 `src` ，必须要用 `lazy-src` 取代。
```JavaScript
<ph-list
  :loading.sync="loading"
  :finished="finished"
  @load="load"
  :isLazyimg="true"
>
  <img
    v-for="(img, i) in imgs"
    :key="i"
    :lazy-src="img"
  />
</ph-list>
```
## API
### props
参数 | 说明 | 类型 | 默认值 |
-|-|-|-|
loading | 是否处于加载状态，加载过程中不触发 `load` 事件 | Boolean | false |
finished | 是否已加载完成，加载完成后不再触发 `load` 事件 | Boolean | false |
isLazyimg | 是否开启图片懒加载。默认 `false` 。如果设为 `true` ，则只会对在可视区域的图片进行按需加载。但与此同时，在拼接列表字符的时候，你不能给列表中的 `img` 元素赋值 `src` ，必须要用 `lazy-src` 取代 | Boolean | false |
### Events
事件名 | 说明 |
-|-|
load | 到达临界点（滚动条与底部距离小于 `60px`）时触发加载的回调时触发 |

> 1. List 会监听浏览器的滚动事件并计算列表的位置，当列表底部与可视区域的距离小于 `60px` 时，List 会触发一次 `load` 事件。
> 2. List 初始化后会触发一次 load 事件，用于加载第一屏的数据。
> 3. `List` 有三种状态，_非加载中_、_加载中_、_加载完成_：
>  * 非加载中：`loading` 为 `false` ，此时会根据列表滚动位置判断是否触发 `load` 事件。
>  * 加载中：`loading` 为 `true` ，表示正在发送异步请求，此时不会触发 `load` 事件。
>  * 加载完成：`finished` 为 `true` ，此时不会触发 `load` 事件。
> 4. 在每次请求完毕后，需要手动将 `loading` 设置为 `false` ，表示加载结束在每次请求完毕后，需要手动将 `loading` 设置为 `false` ，表示加载结束。
