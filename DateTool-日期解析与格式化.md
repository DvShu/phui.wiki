这里只做了简单的格式化与解析，如果还需要更多的功能，推荐使用 [dayjs](https://github.com/iamkun/dayjs#readme)、[momentjs](https://momentjs.com/)
### 引入
```JavaScript
// 配置了按需引入
import { DateTool } from 'phui'

// 未配置按需引入
import DateTool from 'phui/lib/date-tool'
```
### 解析日期
将给定的参数解析为日期格式(Date)
```JavaScript
DateTool.parse('2019-10-21')
DateTool.parse(1734269850212)
```
### 格式化日期
```JavaScript
DateTool.format(date, 'yyyy-mm-dd HH:MM:ss')
```

### 方法
* `parse(dateparam: Date|String|Number) => Date`
  * `dateparam`: 待解析为 `Date` 类型的日期参数，类型可以为：日期格式的字符串(`2019-10-21`)、时间戳、`Date`。
* `format(date: Date|String|Number, pattern: String) => String`
  * `date`: 待格式化字符串的日期，能够被 `parse()` 方法解析的参数都行。
  * `pattern`: 格式化字符串, yyyy - 完整的年份, yy -- 年份的后两位, mm - 月份, 不足两位前置补0, m - 月份, HH - 小时(24小时制), MM - 分钟, ss - 秒, `yyyy-mm-dd HH:MM:ss`、`yyyy/mm/dd HH:MM:ss`