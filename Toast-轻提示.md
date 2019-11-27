文字提示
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
* `this.$toast(options)`
* `this.$toast.success(message, position)`
* `this.$toast.close()`