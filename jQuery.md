### 课时1：Learn how Script Tags and Document Ready Work（开始学习Jquery和准备工作）
现在让我们开始学习最流行的JavaScript库jQuery吧，不用担心JavaScript本身，我们稍后会提到它。

在开始学习使用jQuery之前，我们需要加一些代码到HTML文件中。

首先在页面顶端增加一行script元素，然后写上结束符。

浏览器会运行script 里所有的Javascript，包括jQuery。

在你的script里，添加这个方法:$(document).ready(function() {到你的script，接下来用});结束这个方法

接下来我们来学习如何写方法，方法里面的代码会被浏览器加载。

在没有document ready function以前，你的代码会在HTML没有渲染完成就执行，这样会产生bug。

    <script>
      $(document).ready(function() {
    
      });
    </script>
    <!-- Only change code above this line. -->

    <div class="container-fluid">
      <h3 class="text-primary text-center">jQuery Playground</h3>
      <div class="row">
        <div class="col-xs-6">
          <h4>#left-well</h4>
          <div class="well" id="left-well">
            <button class="btn btn-default target" id="target1">#target1</button>
            <button class="btn btn-default target" id="target2">#target2</button>
            <button class="btn btn-default target" id="target3">#target3</button>
          </div>
        </div>
        <div class="col-xs-6">
          <h4>#right-well</h4>
          <div class="well" id="right-well">
            <button class="btn btn-default target" id="target4">#target4</button>
            <button class="btn btn-default target" id="target5">#target5</button>
            <button class="btn btn-default target" id="target6">#target6</button>
          </div>
        </div>
      </div>
    </div>

### 课时2：Target HTML Elements with Selectors Using jQuery（jQuery 使用选择器获取HTML元素）
现在让我们开始写第一个jQuery语句，所有jQuery方法都是由$开始的，通常称作为 美元符号，或者简称为bling。

jQuery通过选择器来选择一个元素的，然后操作元素做些改变。

举个例子，要让所有的按钮做弹回效果，只要把这段代码写在document ready function里面就可以了。

    $("button").addClass("animated bounce");

我们已经在后台为你引入了jQuery库和Animate.css库，这样你就可以在编辑器里直接可以使用这两个库，进而通过jQuery给button元素添加bounce回弹动画效果。

### 课时3：Target Elements by Class Using jQuery （jQuery使用addClass()方法给元素加class了）
我们用 $("button")来选中按钮，然后用.addClass("animated bounce")给按钮加CSS class。

你只需要用jQuery的.addClass()方法，就可以给元素加class了。

首先，我们来使用$(".well")来获取所有class为well的div元素。

### 课时4：Target Elements by ID Using jQuery （jQuery根据id属性来获取元素）
你还可以根据id属性来获取元素

首先用$("#target3")来选择id为target3的button元素。

注意，就像CSS一样，在id的名字前加上 #。

然后使用jQuery的.addClass()方法来添加 animated和fadeOutclass.

### 课时5：Delete your jQuery Functions （删除没有必要的jQuery函数）
这些动画效果一开始很cool，但是动画太多就有点喧宾夺主了。

在你的document ready function里删掉那三条语句，只留document ready function。

### 课时6：Target the same element with multiple jQuery Selectors（使用jQuery选取器操作同样元素）
现在你已经了解了3种选择器：元素选择器：$("button")、class选择器：$(".btn")、id选择器：$("#target1")。

### 课时7：Remove classes from an element with jQuery （使用jQUery删除HTML元素的class）
你可以通过jQuery的addClass()方法给元素添加class,也可以通过jQueryremoveClass()方法去掉元素上的class。

像下面这样：

    $("#target2").removeClass("btn-default");

### 课时8：Change the CSS of an Element Using jQuery（使用jQUery改变HTML元素的css样式）
我们可以通过jQuery来改变HTML元素的CSS样式。

jQuery有一个叫做.css()的方法能让你改变元素的CSS样式。

我们是这样来把颜色改变成蓝色的:

    $("#target1").css("color", "blue");

这跟通常的CSS语法有点不同，这里CSS的属性和值是在引号内的，并且用逗号分开。

### 课时9：Disable an Element Using jQuery （使用jQUery设置元素不可用）
你还可以用jQuery改变除了CSS以外的属性。比如，你可以让按钮变不可选。

当你把按钮设置成不可选以后，这会让按钮变灰并且不能点击。

jQuery有一个.prop()的方法让你来调整元素的属性.

我们是这样来让按钮不可选的:

    $("button").prop("disabled", true);

### 课时10：Change Text Inside an Element Using jQuery（jQuery使用text()改变文本内容）
jQuery不仅可以改变元素开始标记和结束标记间的文本，甚至可以改变元素标记本身。

jQuery的.html()方法可以添加HTML标签和文字到元素，而元素之前的内容都会被方法的内容所替换掉。

我们是通过em[emphasize]标签来重写和强调标题文本的：

    $("h3").html("<em>jQuery Playground</em>");

jQuery 还有一个类似的方法叫.text()，它只能改变文本但不能修改标记。换句话说，这个方法只会把传进来的任何东西(包括标记)当成文本来显示。

### 课时11：Remove an Element Using jQuery （使用jQuery删除一个html元素）
jQuery 有一个.remove() 的方法可以移除HTML元素

### 课时12：Use appendTo to Move Elements with jQuery（jQuery使用appendTo()移动html元素）
现在让我们尝试把元素从一个div里移到另外一个div里。

jQuery有一个appendTo()方法可以把选中的元素加到其他元素中。

比如，你想让target4从我们的从right-well移到left-well，我们可以这样使用:

    $("#target4").appendTo("#left-well");

### 课时13：Clone an Element Using jQuery（jQuery使用clone()方法拷贝元素）
除了移动元素，你还可以拷贝元素。简单理解：移动元素就是剪切，拷贝元素就是复制。

jQuery的clone()方法可以拷贝元素。

比如，如果我想把target2从left-well拷贝到right-well，我们可以这样写:

    $("#target2").clone().appendTo("#right-well");

你有没有发现两个jQuery方法合在一起使用了？这就叫方法链function chaining，使用起来很方便。

### 课时14：Target the Parent of an Element Using jQuery（jQuery使用parent()操作父级元素）
每个HTML元素根据继承属性都有父parent元素。

jQuery有一个方法叫parent()，它允许你访问指定元素的父元素。

举个例子：让left-well 元素的父元素parent()的背景色变成蓝色。

    $("#left-well").parent().css("background-color", "blue")

### 课时15：Target the Children of an Element Using jQuery（jQuery使用children()操作子级元素）
许多HTML元素都有children(子元素)，每个子元素都从父元素那里继承了一些属性。

jQuery有一个方法叫children()，它允许你访问指定元素的子元素。

举个例子：让left-well 元素的子元素children()的文本颜色变成蓝色。

    $("#left-well").children().css("color", "blue")

### 课时16：Target a Specific Child of an Element Using jQuery（jQuery使用target:nth-child(n) CSS选择器索引操作元素）
你已经看到了当用jQuery选择器通过id属性来选取元素的时候是多么方便，但是你不能总是写这么整齐的id。

幸运的是，jQuery有一些另外的技巧可以达到同样的效果。

jQuery 用CSS选择器来选取元素，target:nth-child(n) CSS选择器允许你按照索引顺序(从1开始)选择目标元素的所有子元素。

示例：你可以给目标元素的第三个子元素添加bounce class。

    $(".target:nth-child(3)").addClass("animated bounce");

### 课时17：Target Even Numbered Elements Using jQuery （jQuery使用选择器操作偶数索引元素）
示例：获取class为target且索引为奇数的所有元素，并给他们添加class。

    $(".target:odd").addClass("animated shake");

记住，jQuery里的索引是从0开始的，也就是说：:odd 选择第2、4、6个元素，因为target#2(索引为1)，target#4(索引为3)，target6(索引为5。

### 课时18：Use jQuery to Modify the Entire Page（使用jQuery修改整个页面）
我们已经玩了这么久的jQuery游乐场，是时候结束这一节了。

我们让整个body都有淡出效果(fadeOut)： $("body").addClass("animated fadeOut");

让我们做一些更为激动人心的事情，给body添加class animated 和hinge 。

    <script>
      $(document).ready(function() {
        $("#target1").css("color", "red");
        $("#target1").prop("disabled", true);
        $("#target4").remove();
        $("#target2").appendTo("#right-well");
        $("#target5").clone().appendTo("#left-well");
        $("#target1").parent().css("background-color", "red");
        $("#right-well").children().css("color", "orange");
        $("#left-well").children().css("color", "green");
        $(".target:nth-child(2)").addClass("animated bounce");
        $(".target:even").addClass("animated shake");
        $("body").addClass("animated hinge");
      });
    </script>

    <!-- Only change code above this line. -->

    <div class="container-fluid">
      <h3 class="text-primary text-center">jQuery Playground</h3>
      <div class="row">
        <div class="col-xs-6">
          <h4>#left-well</h4>
          <div class="well" id="left-well">
            <button class="btn btn-default target" id="target1">#target1</button>
            <button class="btn btn-default target" id="target2">#target2</button>
            <button class="btn btn-default target" id="target3">#target3</button>
          </div>
        </div>
        <div class="col-xs-6">
          <h4>#right-well</h4>
          <div class="well" id="right-well">
            <button class="btn btn-default target" id="target4">#target4</button>
            <button class="btn btn-default target" id="target5">#target5</button>
            <button class="btn btn-default target" id="target6">#target6</button>
          </div>
        </div>
      </div>
    </div>












































































