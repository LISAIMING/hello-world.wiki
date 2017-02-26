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

### 课时13：Change the Font Size of an Element（HTML 设置标签的字体大小）
字号是由样式属性font-size来控制的, 如下：

    h1 {
      font-size: 30px;
    }

让第一个段落和第二个段落的font-size都为16px:

    <style>
      p{
        font-size:16px;}
      }
      .red-text {
        color: red;
      }
    </style>
    <h2 class="red-text">CatPhotoApp</h2>
    <p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
    <p>Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>

### 课时14：Set the Font Family of an Element（HTML 设置标签的字体样式）
用font-family属性来设置元素的字体。

    h2 {
      font-family: Sans-serif;
    }

让所有的p元素都使用Monospace字体:

### 课时15：Import a Google Font（引入Google字体）
用link标签来引入谷歌Lobster字体。

    <link href="https://fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">

### 课时16：Specify How Fonts Should Degrade （HTML 处理多个字体降级）
有几种默认的字体是所有浏览器都可用的，包括Monospace、Serif和Sans-Serif。

当某种字体不可用时，你可以让浏览器自动降级到另一种字体。

例如，如果你想让段落的字体为Helvetica，但你同时想在Helvetica字体不可用时自动降级使用Sans-Serif字体，你可以使用如下CSS样式：

    p {
      font-family: Helvetica, Sans-Serif;
    }

### 课时17：Add Images to your Website（HTML 给页面添加图片）
    <img src="/images/relaxing-cat.jpg">

### 课时18：Size your Images（HTML 调整网页里图片大小）
CSS包含一个控制元素宽度的width属性。像控制字体一样，我们使用px（像素）来指定图片的宽度。

例如，如果我们想要创建一个名为larger-image的类选择器，把HTML元素的宽度设定为500像素，我们使用：

    <style>
      .larger-image {
       width: 500px;
      }
    </style>

### 课时19：Add Borders Around your Elements （HTML 给标签增加边框）
CSS 边框的属性有style(样式)、color(颜色)、width(宽度)、height(高度)等。

举个例子，如果我们想要让一个HTML元素的边框颜色为红色、边框宽度为5像素(px)、边框样式为固体(solid)，代码如下:

    <style>
      .thin-red-border {
        border-color: red;
        border-width: 5px;
        border-style: solid;
      }
    </style>

### 课时20：Add Rounded Corners with a Border Radius（HTML 给标签增加圆角边框）
猫咪图片的边框现在是尖尖的，不够可爱，我们可以通过CSS的一个叫border-radius(边框半径)的属性来让它的边框变成圆的。

### 课时21：Make Circular Images with a Border Radius （HTML 给图像设置圆角边框）
除了像素，你还可以使用百分比来指定border-radius边框半径的值。

给你的猫咪图片一个50%的border-radius。

### 课时22：Link to External Pages with Anchor Elements（HTML 设置链接锚元素外部页面）
a元素，也叫anchor（锚点）元素，既可以用来链接到外部地址实现页面跳转功能，也可以链接到当前页面的某部分实现内部导航功能。

### 课时23：Nest an Anchor Element within a Paragraph（HTML 在p标签内设置锚链接）
Nesting（嵌套）就是把一个元素放在另一个元素里面。

### 课时24：Make Dead Links using the Hash Symbol（HTML 使用#符合设置固定链接）
有时你想为你的网站添加一个a元素，但此时你还不知道要将它们链接到哪儿，此时可以使用固定链接。

把你的a元素的href属性的值替换为一个#，别名hash(哈希)符号，将其变为一个固定链接。

### 课时25：Turn an Image into a Link （HTML 为图片设置超链接）
你可以通过把某元素嵌套进a元素使其变成一个链接。

把你的图片嵌套进a元素。举例如下：

    <a href="#"><img src="/images/relaxing-cat.jpg"></a>

### 课时26：Add Alt Text to an Image for Accessibility（HTML 为图片设置超链接）
alt属性，也被称为alt text, 是当图片无法加载时显示的替代文本。alt属性对于盲人或视觉损伤的用户理解一幅图片中所描绘的内容非常重要，搜索引擎也会搜索alt属性。

简而言之，每一张图片都应该有一个alt属性！

你可以像下面例子中一样为img元素添加一个alt属性：

    <img src="www.your-image-source.com/your-image.jpg" alt="your alt text">

### 课时27：Create a Bulleted Unordered List（HTML 创建项目符号无序列表）
HTML有一个特殊元素，用于创建unordered lists（无序列表）, 或带项目符号的列表。

无序列表以`<ul>`元素开始，并包含一个或多个`<li>`元素。

例如：

    <ul>
      <li>milk</li>
      <li>cheese</li>
    </ul>

### 课时28：Create an Ordered List（HTML 创建有序列表）
HTML有一个特殊元素，用于创建ordered lists（有序列表）, 或数字编号列表。

有序列表以`<ol>`元素开始，并包含一个或多个`<li>`元素。

例如：

    <ol>
     <li>Garfield</li>
      <li>Sylvester</li>
    </ol>

### 课时29：Create a Text Field（HTML 创建文本输入框）
现在让我们来创建一个form(表单)。

Text input(文本输入框)是用来获得用户输入的绝佳方式。

你可以用如下方法创建：

    <input type="text">

注意，input元素是自关闭的。

### 课时30：Add Placeholder Text to a Text Field（HTML 为文本输入框设定预定值）
占位符(placeholder text)是用户在input(输入)框输入任何东西之前放置在input(输入)框中的预定义文本。

你可以用如下方式创建占位符：

    <input type="text" placeholder="this is placeholder text">

### 课时31：Create a Form Element（HTML 添加表单）
使用HTML来构建可以跟服务器交互的Web表单(form)，通过给你的form元素添加一个action属性来达到此目的。

action属性的值指定了表单提交到服务器的地址。

例如：

    <form action="/url-where-you-want-to-submit-form-data"></form>

### 课时32：Add a Submit Button to a Form（HTML 为表单添加提交按钮）
让我们来为你的form添加一个submit(提交)按钮，点击这个按钮，表单中的数据将会被发送到你通过action属性指定的地址上。

下面是submit按钮的例子：

    <button type="submit">this button submits the form</button>

### 课时33：Use HTML5 to Require a Field （HTML 使用HTML5技术把表单设置为必填）
当你设计表单时，你可以指定某些选项为必填项(required)，只有当用户填写了该选项后，用户才能够提交表单。

例如，如果你想把一个文本输入字段设置为必填项，在你的input元素中加上required属性就可以了，你可以使用：
    <input type="text" required>

### 课时34：Create a Set of Radio Buttons（HTML 添加单选框）
多选一的场景就用radio button(单选按钮)

单选按钮只是input输入框的一种类型。

每一个单选按钮都应该嵌套在它自己的label(标签)元素中。

注意：所有关联的单选按钮应该使用相同的name属性。

下面是一个单选按钮的例子：

    <label><input type="radio" name="indoor-outdoor"> Indoor</label>

### 课时35：Create a Set of Checkboxes（HTML 添加复选框）
checkboxes（复选按钮）。

复选按钮是input的输入框的另一种类型。

每一个复选按钮都应该嵌套进label元素中。

所有关联的复选按钮应该具有相同的name属性。

下面是复选按钮的例子：

    <label><input type="checkbox" name="personality"> Loving</label>

### 课时36：Check Radio Buttons and Checkboxes by Default（HTML 使用checked属性设置复选按钮和单选按钮默认被选中）
使用checked属性，你可以设置复选按钮和单选按钮默认被选中。

为此，只需在input元素中添加属性checked

    <input type="radio" name="test-name" checked>

### 课时37：Nest Many Elements within a Single Div Element（HTML 在div元素中嵌套多个元素）
div元素，也被称作division(层)元素，是一个盛装其他元素的通用容器。

所以可以利用CSS的继承关系把div上的CSS传递给它所有子元素。

你可以用`<div>`来标记一个div元素的开始，然后用`</div>`来标记一个div元素的结束。

### 课时38：Give a Background Color to a Div Element（HTML 为div元素设置背景颜色）
你可以用 background-color 属性来设置一个元素的背景颜色。

例如，如果你想把一个元素的背景颜色设置为green，你应该把这些加到你的 style 元素中：

    .green-background {
      background-color: green;
    }

### 课时38：Set the ID of an Element（HTML 为标签添加ID属性）
除了 class属性之外，每一个 HTML 元素还可以使用 id 属性。

使用 id 属性有若干好处，一旦当你开始使用 jQuery 的时候你会有更深的体会。

id 属性应该是唯一的，虽然浏览器并不强制唯一，但基于最佳实践，这一点是被广泛认可的，所以请不要给一个以上的元素设置相同的 id 属性。

下面举例说明了如何设置h2 元素的id属性为cat-photo-app。

    <h2 id="cat-photo-app">

### 课时39：Use an ID Attribute to Style an Element（HTML 使用ID属性设置标签样式）
和类选择器一样，你也可以使用ID选择器来声明样式。

声明一个叫cat-photo-element的ID选择器 ，并设置背景色为绿色。：

    #cat-photo-element {
      background-color: green;
    }
注意：在你的 style 元素内部，定义类选择器必须添加 . 为前缀，定义ID选择器必须添加 # 为前缀。

### 课时40：Adjusting the Padding of an Element（HTML 使用padding布局页面标签）
你可能早已经注意到了这点，所有的 HTML 元素本质上是小的矩形块，代表着某一小块区域。

有三个影响HTML元素布局的重要属性：padding(内边距)、margin(外边距)、border(边框)。

### 课时41：Adjust the Margin of an Element （HTML 使用margin布局页面标签）
元素的外边距 margin 控制元素边框 border 和元素实际所占空间的距离。

### 课时42：Add a Negative Margin to an Element（HTML 使用负值设置页面元素的margin属性）
如果你将一个元素的 margin 设置为负值，元素将会变大。

### 课时43：Add Different Padding to Each Side of an Element（HTML 为不同方向padding设置不同的值）
有时你想要自定义元素，使它的每一个边具有不同的 padding。

CSS 允许你使用 padding-top、padding-right、padding-bottom 和 padding-left来控制元素上右下左四个方向的 padding。




































































































































































































