### 课时1：Say Hello to HTML Element（开始学习HTML标签）
HTML是英文Hyper Text Markup Language(超文本标记语言)的缩写。

h1就是一个HTML元素，h1是header1的简写，意思是一级标题。

大部分元素都有一个开始标记和一个结束标记。

开始标记像这样：`<h1>`

结束标记像这样：`</h1>`

开始标记和结束标记的唯一区别就是结束标记多了一个/。

### 课时2：Headline with the h2 Element（HTML 学习H2标签）
h是英文header标题的缩写，标题无处不在，它的应用范围十分广泛：网站结构、写作文、PPT等。h1是主标题，h2是副标题，h3、h4、h5、h6依次递减字体的大小。

### 课时3：Inform with the Paragraph Element（HTML p标签实战）
P是英文paragraph段落的缩写，经常被用来创建一个段落，就和你写作文一样。

### 课时4：Uncomment HTML（清楚HTML的注释）
注释有两个功能：

1、想让某一段代码不起作用，但你又不想删除这一段代码。

2、就是给代码添加一些说明，方便团队合作或日后自己查看，但又不想影响代码本身。

可以通过删除<!--和-->来删除注释。

### 课时6：Comment out HTML （HTML注释语句学习）
把主标题和段落都注释掉，但把副标题留着：

    <!--h1>Hello World</h1-->

    <h2>我家的猫咪</h2>

    <!--p>Hello Paragraph</p-->

### 课时7：Fill in the Blank with Placeholder Text（HTML用占位符文本填补空白）
    <p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

### 课时8：Delete HTML Elements（删除HTML标签）
Our phone doesn't have much vertical space.

Let's remove the unnecessary elements so we can start building our CatPhotoApp.

### 课时9：Change the Color of Text（HTML 更换文本的颜色）
    <h2 style="color: red">CatPhotoApp</h2>

### 课时10：Use CSS Selectors to Style Elements（使用CSS选择器定义标签）
样式的属性多达几千个，但别担心，按照80-20原则，常用的也就几十个，你完全可以掌握它。

当你键入`<h2 style="color: red">CatPhotoApp</h2>`，你就给h2元素添加了inline style(内联样式)。

内联样式是为元素添加样式的最简单有效的方式，但是更易于维护的方式是使用层叠样式表CSS（Cascading Style Sheets）。

在代码的最顶端，创建一个如下的style元素：

    <style>
    </style>

在这个style元素内, 你可以为所有的h2元素创建一个元素选择器。比如，如果你想要将所有的h2元素设置为红色, 你的代码应该看起来像这样：

    <style>
      选择器 {属性名称: 属性值;}
      h2 {color: red;}
    </style>

    <style>
      h2{color:blue;}
    </style>
    <h2>CatPhotoApp</h2>

### 课时11：Use a CSS Class to Style an Element（使用一个CSS Class去给标签定义Style）
我们先声明一个类选择器：

    <style>
      .blue-text {
        color: blue;
      }
    </style>

上面的代码在 `<style>` 标记中声明了一个叫做 blue-text 的类样式。

然后在h2元素上应用我们声明的类选择器：

    <h2 class="blue-text">CatPhotoApp</h2>

注意：在CSS中，类选择器应该添加.为前缀。

而在HTML中，class属性不能添加.为前缀。

这是因为在CSS中如果类选择器前不添加. 浏览器就会误认为类选择器是一个元素选择器

    <style>
      .red-text {
        color: red;
      }
    </style>
    <h2 class="red-text">CatPhotoApp</h2>

### 课时12：Style Multiple Elements with a CSS Class（使用一个CSS Class去给标签定义Style）
    <style>
      .red-text {
        color: red;
      }
    </style>
    <h2 class="red-text">CatPhotoApp</h2>
    <p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

### 课时13：Style Multiple Elements with a CSS Class（使用一个CSS Class去给标签定义Style）










































































































































































































































































































