<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title></title>
    <style>
        #box{
            /*border: 1px solid #000;*/
            width: 400px;
            height: 400px;
            overflow: hidden;
        }
        .small_box{
            /*border: 1px solid #000;*/
            width: 120px;
            height: 120px;
            float: left;
            border-radius: 5px;
            margin: 3px;
            background: orangered;
            text-align: center;
            line-height: 120px;
        }
    </style>
</head>
<body>
    <div id="box">
        <div class="small_box">1</div>
        <div class="small_box">2</div>
        <div class="small_box">3</div>
        <div class="small_box">4</div>
        <div class="small_box">5</div>
        <div class="small_box">6</div>
        <div class="small_box">7</div>
        <div class="small_box">8</div>
        <div class="small_box">9</div>
    </div>
<!--①还可以使用定位布局，给每一个小格子设置position: absolute;
    第一行left：120+3px;240+6px;360+9px；
    第二行top：120+3px；left：120+3px;240+6px;360+9px
    第三行top:240+6px;left：120+3px;240+6px;360+9px
    ②table布局比较复杂，不容易控制样式，th，tr嵌套麻烦-->
</body>
</html>