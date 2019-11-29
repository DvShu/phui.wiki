自定义的输入框，支持限定只能输入数字（与原生的 `number` 不同，原生的 `number` 会在末尾生成样式比较丑的计步器）。
## 引入
```JavaScript
import Vue from 'vue'
import { Input } from 'phui'

Vue.compoment('ph-input', Input)
```
## 使用
```JavaScript
<p>只输入正整数</p>
<ph-input type="positive_integer" placeholder="请输入正整数"></ph-input>

<p>只能输入整数</p>
<ph-input type="integer" placeholder="请输入整数"></ph-input>

<p>只能输入正数</p>
<ph-input type="positive_number" placeholder="请输入正数"></ph-input>

<p>只能输入数字</p>
<ph-input type="number" placeholder="请输入数字"></ph-input>

<p style="margin-top: 30px;">验证手机号(11位数字)</p>
<ph-input
  type="text"
  placeholder="请输入手机号"
  name="tel"
  :err-tip="errTips.telTip"
  v-model="param.tel"
  @input="input"
></ph-input>


import { Validator } from 'phui'

export default {
  name: 'Input',
  data () {
    return {
      param: {
        tel: ''
      },
      errTips: {
        telTip: ''
      }
    }
  },
  created () {
    this.$validator = new Validator([{
      key: 'tel',
      rule: 'tel',
      message: '请输入正确的手机号'
    }])
  },
  methods: {
    input (name, value) {
      this.$validator.validateKey(name, value, (err) => {
        if (err) {
          this.errTips[err.key + 'Tip'] = err.message
        } else {
          this.errTips[name + 'Tip'] = ''
          console.log('手机号验证成功')
        }
      })
    }
  }
}
```
## API
### props
参数 | 类型 | 说明 | 可选值 | 默认值 |  
-|-|-|-|-|
v-model/value | String/Number | 绑定值 | - | - |
placeholder | String | 默认提示占位符(原生属性) | - | - |
err-tip | String | 错误提示 | - | - | 
type | String | 类型 | text(文本)、password(密码)、positive_integer(正整数)、integer(整数)、positive_number(正数)、number(数字) | text |
autocomplete | String | 是否自动完成(原生属性) | on、off | on |
name | String | (原生属性) | - | - |
readonly | Boolean | 是否只读(原生属性) | - | false |
maxlength | Number | 最多输入字符数(原生属性) | - | - |
list | String | input 输入框的候选数据(原生属性) | - | - |
### Events
事件名 | 说明 | 回调参数 | 回调参数说明 |
-|-|-|-
input | 在 Input 值改变时触发 | (name: String, value: String) | name: 传递的绑定的 input 的name, value: 输入框的值 |

