移动端的日期选择组件，基于 input-type 属性实现的。
```JavaScript
<template>
  <ph-date-picker
    v-model="date"
    value-format="yyyy/mm/dd"
    default-value="2022/2/22"
  ></ph-date-picker>
</template>

<script>
export default {
  name: 'DatePickerDemo',
  data: function () {
    return {
      date: new Date()
    }
  }
}
</script>
```
`v-model` 为组件的绑定值，如果没有为组件传递 `default-value` 属性，将会以此绑定值作为初始值。
> 备注说明：
> 1. 这个组件是基于 `input-type` 属性实现的，这个属性在移动端的浏览器上效果最佳，所以建议用手机打开这个页面查看具体的效果。
> 2. 每个手机、每个浏览器对于 `input-type` 的实现不一样，所以在不同的浏览器上表现形式不一样。
> 3. 有的浏览器有实现清楚功能，点击清楚后，组件的日期将会重置为当前日期。
> 4. 暂时只支持 `date` 类型，后续会支持 `datetime-local` (年月日时分) 选择。
### Props  

属性 | 类型 | 说明 | 默认值 | 备注 |  
-|-|-|-|-
value-format | String | 日期显示的格式 | yyyy-mm-dd | yyyy - 年、yy - 年份的后两位、mm - 月, 如果不足两位数, 前置补0、m - 月、dd / d - 日期、H / HH - 小时[24小时制]、M / MM - 分钟、s / ss - 秒 |  
default-value | String/Date/Number | 默认时间 | - | 如果没有传该属性，则组件将会以 `v-model` 绑定的组件值作为初始值；如果两个同时设置，则默认值的优先级以这个属性为准。组件的实际默认值顺序优先级：`default-value` > `v-model` > `new Date()` |