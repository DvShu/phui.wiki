文字提示  
弹出的提示信息 3 秒后结束
```JavaScript
this.$toast('文字提示')
```
不同状态(成功、失败)
带状态的提示，默认显示在屏幕底部
```JavaScript
this.$toast.success('成功')

this.$toast.fail('失败')
```
弹出位置
```JavaScript
this.$toast({
  message: 'Toast 轻提示',
  position: 'top' // middle, bottom
})
```
### 方法
* `this.$toast(options: String|Object)`  
  弹出提示信息，弹出的提示信息将于 3 秒后自动关闭  
  如果 `options` 参数是 String，则直接显示默认的提示。如果为 `Object` 类型，则支持以下配置：

  参数 | 类型 | 默认值 | 说明 |
  -|-|-|-|
  customClass | String | - | 自定义 Toast 的样式 |
  type | String | - | 显示不同状态的消息，现在仅提供 success,fail 两种状态 |
  message | String | '' | 提示信息 |
  position | String | middle | 提示信息显示位置，支持 top|middle|bottom
 
* `this.$toast[success|fail](message: String, position: String)`  
  显示 成功/失败 状态的轻提示，注意这个时候，提示的显示位置是底部弹出
* `this.$toast.close()`  
  手动结束 `Toast` 提示