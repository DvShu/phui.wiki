进行简单的数据验证, 例如表单数据上传之前进行参数验证。如果需要进行一些复杂的数据验证，例如带有数组的，推荐其它的框架，例如：[async-validator](https://github.com/yiminghe/async-validator)、[validate.js](https://github.com/ansman/validate.js)、[validatorjs](https://github.com/skaterdav85/validatorjs)……
### 引入
```JavaScript
// 配置了按需引入
import { Validator } from 'phui'

// 未配置按需引入，需要进行单独引入
import Validator from 'phui/lib/validator'
```
### 使用
```JavaScript
/* 1. 定义规则 */
var rules = [
  {
    key: 'name',
    rule: 'required',
    message: '请输入名称'
  },
  {
    key: 'password',
    rule: 'required',
    message: '请输入密码'
  },
  {
    key: 'password2',
    rule: 'required|same:password',
    message: '两次密码不一致'
  },
  {
    key: 'tel',
    rule: 'tel',
    message: '请输入手机号'
  },
  {
    key: 'code',
    rule: /^\d{4}$/,
    message: '请输入正确的验证码'
  }
]

/* 2. 构造验证器 */
var validator = new Validator(rules)

/* 3. 进行验证 */
var data = {
  name: 'name'
} // 待验证的数据

// 验证所有的数据
validator.validate(data, function (errors) {
  if (!errors) { /* 验证成功 */
  ……
  } else {
    console.log(errors[0].key + ' & ' + errors[0].message)
  }
})

// 只验证单一字段(只验证指定 key 的数据)
validator.validateKey('name', 'name', function (err) {
  if (err) { // 验证失败
    console.log(err.key + ' & ' + err.message);
  } else { // 验证成功
    // ……
  }
});
```
### 方法
* validator.validate(data, fn): 进行数据验证
  * data: `Object` 待验证的数据
  * fn: `function(errs)` 验证完成后的回调，该回调函数接收一个错误列表的参数，如果验证成功，则 `errs` 错误列表为 `null`；如果验证失败，则 errs 就是失败的错误。
* validator.validateKey(key, value, fun): 验证单一字段的值
  * key: 待验证的字段 `key`，必须与配置的 `rules` 中的 `key` 保持一致。

验证器会在验证到任何一个错误的时候，就结束验证

### 默认的规则列表
以下说明的规则列表，已经默认集成进去了。不再需要进行额外的配置。  

规则 | 说明 | 错误信息 
-|-|- 
required | 验证必填项, 非空 | - |
tel | 验证手机号, 11位数字 | 请输入手机号 |
same:key | 验证相等, 当前字段的值必须与 `:` 后对应的字段的值相等 | - |