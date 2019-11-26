常用于主动操作后的反馈提示。
### 引入
```JavaScript
// 1. 配置了按需引入
import { Message } from 'phui'
// 2. 为配置按需引入
import Message from 'phui/lib/message'

// a. 全局使用，在 main.js 中配置
// 配置每次弹出 Message 消息提示时使用的自定义的样式
Message.className('message-tip')
// 配置到 Vue 上好进行全局使用
Vue.prototype.$message = Message
```
### 基础用法
从顶部弹出，3 秒后自动消失。
```JavaScript
this.$message('这是一条消息提示')
// or
Message.$message('这是一条消息提示')
```
### 不同状态的提示信息
用来显示 [成功、警告、失败、信息] 的消息提示。
```JavaScript
this.$message.success('成功')
this.$message.error('失败')
this.$message.warn('警告')
this.$message.info('信息')

this.$message({
  message: '成功',
  type: 'success'
})
```
### 方法
* `Message(options: String|Object)`
弹出消息提示，涵盖所有功能的方法。  
options 参数可以是 String 类型，也可以是 Object 类型的。如果 options 参数是 String 类型的，则直接显示一条默认的信息提示；如果 options 是 Object 类型，则可以通过以下配置涵盖所有功能的提示：  

参数 | 说明 | 类型 | 可选值 | 默认值 |  
-|-|-|-|-|
message | 提示消息内容 | String | - | - |
type | 提示消息类型 | String | info,warn,error,success | info |
customClass | 自定义提示消息 class，这里配置的 costomClass 优先级高于通过 `customClass()` 方法配置的全局 `class` | String | - | - |

* `Message.[success|info|warn|error](message, customClass)`
显示相应的状态的提示信息

* `Message.customClass(customClass)`
注册全局的提示信息的 class 这样就不用在每次都弹出的时候，都配置 `customClass` ，如果同时配置了局部的 `customClass` 和 全局的 `customClass` ，则优先级为局部的优先于全局的。