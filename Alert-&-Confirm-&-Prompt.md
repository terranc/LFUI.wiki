使用第三方插件：[SweetAlert](http://t4t5.github.io/sweetalert/)

在对应dom节点上使用@click触发事件

### Alert
示例: `<btn @click="alert('Good job!', 'you clicked the button!', 'success')">alert</btn>`

- arguments[0]: 主提示内容
- arguments[1]: 详细提示内容
- arguments[2]: 提示类型（success|error）

### Confirm
代码示例： 

    swal({
        title: "Are you sure?",
        text: "You will not be able to recover this imaginary file!",
        type: "warning",
        showCancelButton: true,
        confirmButtonColor: "#DD6B55",
        confirmButtonText: "Yes, delete it!",
        closeOnConfirm: false
    },
    function() {
        swal("Deleted!", "Your imaginary file has been deleted.", "success");
    });




### Prompt
代码示例：

    swal({
        title: "An input!",
        text: "Write something interesting:",
        type: "input",
        showCancelButton: true,
        closeOnConfirm: false,
        animation: "slide-from-top",
        inputPlaceholder: "Write something"
    },
    function(inputValue) {
        if (inputValue === false) return false;
        if (inputValue === "") {
            swal.showInputError("You need to write something!");
            return false
        }
        swal("Nice!", "You wrote: " + inputValue, "success");
    });


