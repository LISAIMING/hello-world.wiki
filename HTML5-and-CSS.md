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

    <link href="https://fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">
    <style>
      .red-text {
        color: red;
      }
  
      #cat-photo-form{
        background-color: green;
      }

      h2 {
        font-family: Lobster, Monospace;
      }

      p {
        font-size: 16px;
        font-family: Monospace;
      }

      .thick-green-border {
        border-color: green;
        border-width: 10px;
        border-style: solid;
        border-radius: 50%;
      }

      .smaller-image {
        width: 100px;
      }

      .gray-background {
        background-color: gray;
      }
    </style>

    <h2 class="red-text">CatPhotoApp</h2>

    <p>Click here for <a href="#">cat photos</a>.</p>

    <a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back" src="/images/relaxing-cat.jpg"></a>

    <div class="gray-background">
      <p>Things cats love:</p>
      <ul>
        <li>cat nip</li>
        <li>laser pointers</li>
        <li>lasagna</li>
      </ul>
      <p>Top 3 things cats hate:</p>
      <ol>
        <li>flea treatment</li>
        <li>thunder</li>
        <li>other cats</li>
      </ol>
    </div>

    <form action="/submit-cat-photo" id="cat-photo-form">
      <label><input type="radio" name="indoor-outdoor" checked> Indoor</label>
      <label><input type="radio" name="indoor-outdoor"> Outdoor</label>
      <label><input type="checkbox" name="personality" checked> Loving</label>
      <label><input type="checkbox" name="personality"> Lazy</label>
      <label><input type="checkbox" name="personality"> Energetic</label>
      <input type="text" placeholder="cat photo URL" required>
      <button type="submit">Submit</button>
    </form>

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

### 课时44：Add Different Margins to Each Side of an Element （HTML 为不同方向margin设置不同的值）
有时你想要自定义元素，使它的每一个边具有不同的 margin。

CSS 允许你使用 margin-top、margin-right、margin-bottom 和 margin-left 来控制元素上右下左四个方向的 margin。

### 课时45：Use Clockwise Notation to Specify the Padding of an Element （HTML CSS中padding简写）
除了分别指定元素的 padding-top、padding-right、padding-bottom 和 padding-left 属性外，你还可以集中起来指定它们，举例如下：

    padding: 10px 20px 10px 20px;

这四个值以顺时针方式排列：顶部、右侧、底部、左侧，简称：上右下左。

### 课时46：Use Clockwise Notation to Specify the Margin of an Element（HTML CSS中margin简写）
除了分别指定元素的 margin-top、margin-right、margin-bottom 和 margin-left 属性外，你还可以集中起来指定它们，举例如下：

    margin: 10px 20px 10px 20px;

这四个值以顺时针方式排列：顶部、右侧、底部、左侧，简称：上右下左。

### 课时47：Style the HTML Body Element（CSS 样式的继承）
现在让我们来一个全新的开始，讲一讲 CSS 继承。

每一个 HTML 页面都有一个 body 元素。

通过将其 background-color 设置为黑色，我们可以证明 body 元素的存在。

我们可以通过将下面的代码添加到我们的 style 元素来做到这一点：

    body {
      background-color: black;
    }

### 课时48：Inherit Styles from the Body Element （CSS 继承Body元素样式）
现在我们证明了每一个 HTML 页面都有一个 body 元素，并且其 body 元素同样能够应用样式。

记住，你可以像对其他 HTML 元素一样对你的 body 元素应用样式，并且所有其他元素将继承你的 body 元素的样式。

### 课时49：Prioritize One Style Over Another（CSS 样式的覆盖）
有时你的 HTML 元素会得到相互冲突的多个样式。

 class 会 override（覆盖） body 元素的 color: green; CSS 属性

### 课时50：Override Styles in Subsequent CSS（CSS 多个class处理样式覆盖）
在` <style>` 部分中 class 声明的顺序却非常重要，第二个声明总是比第一个具有优先权。

### 课时51：Override Class Declarations by Styling ID Attributes （CSS 通过ID的样式属性覆盖class类的声明）
你声明的这个 CSS 在 pink-text类选择器的上面还是下面是无所谓的，因为 id 属性总是具有更高的优先级。

### 课时52：Override Class Declarations with Inline Styles（CSS 通过内联样式覆盖class类的声明）
还有其他覆盖 CSS 的方法。试着用 in-line style（行内样式）

### 课时53：Override All Other Styles by using Important（CSS 通过使用Important覆盖所有其他样式）
还有最后一种覆盖 CSS 的方法，这是所有方法中最强大的，但是在讲它之前，我们先讲讲为什么你要覆盖 CSS。

很多情况下，你会使用 CSS 库，这些库可能会意外覆盖掉你自己的 CSS。所以当你需要确保某元素具有指定的 CSS 时，你可以使用 !important。

    <style>
      body {
        background-color: black;
        font-family: Monospace;
        color: green;
      }
      #orange-text {
        color: orange;
      }
      .pink-text {
        color: pink !important;
      }
      .blue-text {
        color: blue;
      }
    </style>
    <h1 id="orange-text" class="pink-text blue-text" style="color: white">Hello World!</h1>

### 课时54：Use Hex Code for Specific Colors（CSS 通过使用十六进制代码设置特定的颜色）
你是否知道在 CSS 中还有其他表示颜色的方法？其中的一种方法称作 hexadecimal code（十六进制编码），简写为 hex code。

我们通常使用 decimals，也就是十进制数字，它对每一位数字使用符号0到9来表示。Hexadecimals （或 hex）是十六进制数字，这意味着它使用十六个不同的符号。像十进制那样，符号 0-9 代表数值零到九，再使用 A、B、C、D、E、F 代表数值十到十五。合在一起，用 0 到 F 可以代表 hexadecimal 中的每一位数字，共为我们提供 16 个可能的数值。

在 CSS 中，我们可以使用 6 位十六进制数字来表示颜色，每 2 位分别表示红色 (R)、绿色 (G) 和蓝色 (B) 成分。例如，#000000 是黑色，同时也是可能的数值中最小的。

### 课时55：Use Hex Code to Color Elements White（CSS 十六进制白色表达方式）
0 是 hex code（十六进制编码）中最小的一个，它代表颜色的完全缺失。

F 是 hex code（十六进制编码）中最大的一个，它代表最大可能的亮度。

把 background-color 的 hex code 修改为 #FFFFFF，以把 body 元素的背景改为白色。

### 课时56：Use Hex Code to Color Elements Red （CSS 十六进制RGB红色表达方式）
你可能会疑惑为什么我们使用6位数来表示一种颜色而不是只用一位或二位，答案是使用6位数可提供给我们巨大数量的颜色变化。

会有多少种可能的颜色？16 个值和 6 个位置意味着我们有 16 的 6 次方，或者说超过 1600 万种可能的颜色。

Hex code 遵循 red-green-blue（红-绿-蓝），或者叫 rgb 格式。hex code 中的前两位表示颜色中红色的数量，第三四位代表绿色的数量，第五六位代表蓝色的数量。

所以要得到绝对的纯红色，你只需要在第一和第二位使用 F （最大可能的数值），且在第三、第四、第五和第六位使用 0 （最小可能数值）。

### 课时57：Use Hex Code to Color Elements Green（CSS 十六进制RGB绿色表达方式）
要得到绝对的纯绿色，你只需要在第三和第四位使用 F （最大可能的数值），且在其它位使用 0 （最小可能数值）。

### 课时58：Use Hex Code to Color Elements Blue （CSS 十六进制RGB蓝色表达方式）
要得到绝对的纯蓝色，你只需要在第五和第六位使用 F （最大可能的数值），且在其它位使用 0 （最小可能数值）。

### 课时59：Use Hex Code to Mix Colors（CSS 十六进制RGB混合颜色）
从这三种纯色（红、绿、蓝），我们能得到 1600 万种其它的颜色。

例如，橙色是纯红，混合一些绿，没有蓝。

### 课时60：Use Hex Code to Color Elements Gray（CSS 灰色度设置）
我们也可以通过平均混合所有三种颜色得到不同灰度等级的灰色。

    <style>
      body {
        background-color: #808080;
      }
    </style>

### 课时61：Use Hex Code for Specific Shades of Gray （CSS 不同等级的灰度设置）
通过平均混合所有三种颜色，我们还可以得到其他色度等级的灰色，这样我们可以非常接近纯黑色。

通过对 background-color 应用 hex code 值 #111111 以把 body 元素的背景色设置为深灰色。

### 课时62：Use Abbreviated Hex Code（CSS 十六进制RGB表达式缩写）
许多人对超过 1600 万种颜色感觉十分地抓狂，并且 hex code 非常难以记忆。幸运的是，你可以缩短它。

例如，红，hex code 是 #FF0000 ，可被缩写成 #F00。也就是说，一位表示红，一位表示绿，一位表示蓝。

这会把所有可能的颜色数减少至大约 4000 种，但是浏览器会把 #FF0000 和 #F00 解释为完全相同的颜色。

### 课时63：Use RGB values to Color Elements（CSS 使用rgb属性设定颜色）
在 CSS 中表示颜色的另一个方法是使用 rgb 值。

代表黑色的 RGB 值看起来是下面的样子：

rgb(0, 0, 0)

代表白色的 RGB 值看起来是下面的样子：

rgb(255, 255, 255)

使用 rgb，你通过 0 至 255 之间的一个数字来指定每种颜色的亮度，而不是像 hex code 那样使用六个十六进制数字。

如果你做个算术，16 乘以 16 总共有 256 个值，所以从零开始计数的 rgb，和 hex code 一样有完全相同数量的可能数值。

### 课时63：Use RGB to Color Elements White（CSS 使用rgb属性设定白色）
    body {
        background-color: rgb(255, 255, 255);
      }

### 课时64：Use RGB to Color Elements Red（CSS 使用rgb属性设定红色）
rgb(255, 0, 0)

### 课时65：Use RGB to Color Elements Green（CSS 使用rgb属性设定绿色）
rgb(0, 255, 0)

### 课时66：Use RGB to Color Elements Blue（CSS 使用rgb属性设定蓝色）
rgb(0, 0, 255)

### 课时67：Use RGB to Mix Colors （CSS 使用rgb属性设定混合颜色）
rgb(255, 165, 0)


















































































































