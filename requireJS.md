define方法用于定义模块，RequireJS要求每个模块放在一个单独的文件里


//别名配置
requirejs.config({
    paths: {
        jquery: 'jquery.min' //可以省略.js
    }
});
//引入模块，用变量$表示jquery模块
requirejs(['jquery'], function ($) {
    $('body').css('background-color','red');
});
引入模块也可以只写require()。requirejs通过define()定义模块，定义的参数上同。在此模块内的方法和变量外部是无法访问的，只有通过return返回才行

// define 模块
define(['jquery'], function ($) {//引入jQuery模块
    return {
        add: function(x,y){
            return x + y;
        }
    };
});
将该模块命名为math.js保存。

// main.js引入模块方法
require(['jquery','math'], function ($,math) {
    console.log(math.add(10,100));//110
});
