示例代码：

    <btn type="secondary" data-toggle="tooltip" data-placement="top" title="会在上边显示">上</btn>

说明：

包含data-toggle="tooltip"的选择器索引，以及确定提示位置的data-placement和要显示的内容。

data-placement: 'top' | 'right' | 'bottom' | 'left'

实例化tooltips方法：

    $(() => {
      $('[data-toggle="tooltip"]').tooltip();
    });



