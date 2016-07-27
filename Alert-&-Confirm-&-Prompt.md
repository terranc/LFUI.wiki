使用第三方插件：[SweetAlert](http://t4t5.github.io/sweetalert/)

引入所需的sweetalert.css和sweetalert.js

### Alert
代码示例：`swal("Good job!", "You clicked the button!", "success")`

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


