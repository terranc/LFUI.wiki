属性：

- current-page: (Number required)
- total-item: (Number)
- visible-page: (Number)
- show-go: true | false(default) 是否显示跳转页码输入框)
- url：以链接方式跳转获取数据时的url, {page}为页面变量字段
 - 示例：`'http://baidu.com' + '?p={page}'`

事件：

- current-change事件