在对应dom节点上使用@click触发事件

### Dialog
示例: `<btn @click="dialog('id', Object)">alert</btn>`

参数说明：
- id: 要设置的id
- Object
  - title
  - desc
  - type: 'alert' | 'confirm'
  - event: 确定按钮触发的事件
  - foot