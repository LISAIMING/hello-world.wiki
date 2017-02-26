### 课时1：Use Responsive Design with Bootstrap Fluid Containers（使用Bootstrap设计响应式页面）
现在让我们回到我们的Cat Photo应用。这次，我们将用流行的响应式框架Bootstrap来美化它。

Bootstrap将会根据你的屏幕的大小来调整HTML元素的大小 —— 强调 响应式设计的概念。

通过响应式设计，你无需再为你的网站设计一个手机版的。它在任何尺寸的屏幕上看起来都会不错。

你仅需要通过添加下列代码到你的HTML开头来将Bootstrap添加到任意应用中：

    <link rel="stylesheet" href="//cdn.bootcss.com/bootstrap/3.3.1/css/bootstrap.min.css"/>

首先，我们需要把所有的HTML内容放在class为container-fluid的div下。

### 课时2：Make Images Mobile Responsive （通过Bootstrap使图片适配手机显示）
通过Bootstrap，我们要做的只是给图片添加 img-responsive class属性。这样图片的宽度就能完美地适配你的页面的宽度了。

### 课时3：Center Text with Bootstrap （通过Bootstrap使文本居中）
既然我们在使用Bootstrap，我们可以通过居中头部元素来使它看起来更棒。 我们所要做的只是把text-center class属性添加给 h2 元素。

### 课时4：Create a Bootstrap Button（通过Bootstrap添加一个按钮）
Bootstrap有它自己的 button 按钮风格， 看起来要比默认的按钮好看得多。

在三只猫咪图片下面创建一个新的 button 元素。给它添加 btn class 属性以及"Like"文本。

### 课时5：Create a Block Element Bootstrap Button（添加一个Bootstrap块级元素按钮）
通常情况下，你的 button 元素仅与它所包含的文本一样宽。通过使其成为块级元素，你的按钮将会伸展并填满页面整个水平空间，任何在它之下的元素都会跟着浮动至该区块的下一行。

注意，这些按钮仍然需要 btn class。

添加Bootstrap的 btn-block class 到你的按钮。

### 课时6：Taste the Bootstrap Button Color Rainbow（尝试给一个Bootstrap按钮添加颜色）
深蓝色btn-primary是你的应用的主要颜色，被用在那些用户主要采取的操作上。

添加Bootstrap的 btn-primary class 属性到按钮标签上。

注意：这个按钮仍然需要 btn 和 btn-block 属性！

### 课时7：Call out Optional Actions with Button Info （Bootstrap按钮多种颜色属性设定）
Bootstrap自带了一些预定义的按钮颜色。浅蓝色 btn-info 被用在那些用户可能会采取的操作上。

在你的 "Like" 按钮下面添加一个文本为 "Info" 的块级Bootstrap按钮，并为其添加 btn-info 和 btn-block class属性。

### 课时8：Warn your Users of a Dangerous Action（添加一个Bootstrap警告按钮）
Bootstrap自带了一些预定义的按钮颜色。红色btn-danger被用来提醒用户该操作具有“破坏性”，例如删除一张猫的图片。

创建一个文本为 "Delete" 的按钮，并且给它添加 class btn-danger。

### 课时9：Use the Bootstrap Grid to Put Elements Side By Side（使用Bootstrap做页面布局）
Bootstrap 使用一种响应式网格布局——可轻松实现将多个元素放入一行并指定各个元素的相对宽度的需求。Bootstrap 中大多数的class属性都可以设置于 div 元素中。

栅格系统对手机、平板电脑、PC电脑的屏幕尺寸设置了不同样式，可以有更多的选择，有下列几种情况：

1. 屏幕设备尺寸大于1200px 选择col-lg

2. 屏幕设备尺寸在970px到1200px 选择col-md

3. 屏幕设备尺寸在768px到970px 选择col-sm

4. 屏幕设备尺寸小于768px 选择col-xs

### 课时10：Ditch Custom CSS for Bootstrap（为Bootstrap定义自定义CSS）
用 Bootstrap 内置的样式来替换我们之前自定义的样式。

### 课时11：Use Spans for Inline Elements（使用Bootstrap span标签来创建行内元素）
通过使用 span 元素，你可以把几个元素放在一起。你甚至可以用此为一个元素的不同部分指定样式。

把 "Things cats love" 中的 "love" 放到 span 标签下。然后为其添加 text-danger class 来使文字变成红色。

下面是完成后 "Top 3 things cats hate" 元素的显示效果：

    <p>Top 3 things cats <span class = "text-danger">hate:</span></p>

### 课时12：Create a Custom Heading（使用Bootstrap设计一个头部导航）
让我们来为Cat Photo 应用做一个导航吧，把标题和惬意的猫图片放在同一行。

记住，Bootstrap使用响应式栅格系统，这使得把元素放入行内并为每个元素指定宽度变得很容易。大部分的 Bootstrap的 class 都可以被用在 div 元素上。

### 课时13：Add Font Awesome Icons to our Buttons（在按钮上使用Font Awesome图标）
Font Awesome 是一个非常方便的图标库。这些图标都是矢量图形，被保存在 .svg 的文件格式中。这些图标就和字体一样，你可以通过像素单位指定它们的大小，它们将会继承其父HTML元素的字体大小。

你可以将 Font Awesome 图标库增添至任何一个应用中，方法很简单，只需要在你的 HTML 头部增加下列代码即可：

    <link rel="stylesheet" href="//cdn.bootcss.com/font-awesome/4.2.0/css/font-awesome.min.css"/>

i 元素起初一般是让其它元素有斜体(italic)的功能，不过现在一般用来指代图标。你可以将 Font Awesome 中的 class 属性添加到 i 元素中，把它变成一个图标，比如：

    <i class="fa fa-info-circle"></i>

### 课时14：Add Font Awesome Icons to all of our Buttons（为所有按钮添加Font Awesome图标）
使用 Font Awesome 分别为你的 info 按钮添加 info-circle 图标，为你的 delete 按钮添加 trash 图标。

### 课时15：Responsively Style Radio Buttons （使用Bootstrap 响应式单选按钮）
你还可以将 Bootstrap 的 col-xs-*用在 form 元素中。这样的话，我们的单选按钮就可以均匀地在页面上展开，不需要知道屏幕的分辨率有多宽。

### 课时16：Responsively Style Checkboxes （使用Bootstrap 响应式复选框）
将你所有的复选框都放置于一个 <div class="row"> 元素中。然后分别把每个按钮都放置于一个 <div class="col-xs-4"> 元素中。

### 课时17：Style Text Inputs as Form Controls （使用Form Controls设置输入框样式）
你可以在你的 button 提交按钮上添加 Font Awesome的 fa-paper-plane 图标，方法是在元素中增加 <i class="fa fa-paper-plane"></i> 。

给你表单的文本输入框增加 classform-control 。在你的表单提交按钮中增加 class btn btn-primary 。同样，在这个提交按钮中增加 Font Awesome 的 fa-paper-plane 图标。

### 课时18：Line up Form Elements Responsively with Bootstrap （使用Bootstrap水平排列的表单）
现在让我们把 input 元素和提交按钮 button 放到同一行。我们将用和之前一样的方法：通过使用拥有 row class 属性的 div 元素和其它在它之内的具有 col-xs-* class 属性的 div 元素。

将你的表单中的 input 文本框和提交按钮 button 放到一个具有 row class 属性的 div 元素中。 将你的 input 放置于 class 为 col-xs-7 的 div元素中。 将你的表单的提交按钮 button 放置于 class 属性为 col-xs-5 的 div 元素中

    <link href="//fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">
    <style>
      h2 {
        font-family: Lobster, Monospace;
      }

      .thick-green-border {
        border-color: green;
        border-width: 10px;
        border-style: solid;
        border-radius: 50%;
      }

    </style>

    <div class="container-fluid">
      <div class="row">
        <div class="col-xs-8">
          <h2 class="text-primary text-center">CatPhotoApp</h2>
        </div>
        <div class="col-xs-4">
          <a href="#"><img class="img-responsive thick-green-border" src="/images/relaxing-cat.jpg"></a>
        </div>
      </div>
      <img src="/images/running-cat.jpg" class="img-responsive">
      <div class="row">
        <div class="col-xs-4">
          <button class="btn btn-block btn-primary"><i class="fa fa-thumbs-up"></i> Like</button>
        </div>
        <div class="col-xs-4">
          <button class="btn btn-block btn-info"><i class="fa fa-info-circle"></i> Info</button>
        </div>
        <div class="col-xs-4">
          <button class="btn btn-block btn-danger"><i class="fa fa-trash"></i> Delete</button>
        </div>
      </div>
      <p>Things cats <span class="text-danger">love:</span></p>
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
      <form action="/submit-cat-photo">
        <div class="row">
          <div class="col-xs-6">
            <label><input type="radio" name="indoor-outdoor"> Indoor</label>
          </div>
          <div class="col-xs-6">
            <label><input type="radio" name="indoor-outdoor"> Outdoor</label>
          </div>
        </div>
        <div class="row">
          <div class="col-xs-4">
            <label><input type="checkbox" name="personality"> Loving</label>
          </div>
          <div class="col-xs-4">
            <label><input type="checkbox" name="personality"> Lazy</label>
          </div>
          <div class="col-xs-4">
            <label><input type="checkbox" name="personality"> Crazy</label>
          </div>
        </div>
         <div class="row">
        <div class="col-xs-7">
           <input type="text" class="form-control" placeholder="cat photo URL" required>
          </div>
           <div class="col-xs-5">
        <button type="submit" class="btn btn-primary"><i class="fa fa-paper-plane"></i> Submit</button>
             </div>
           </div>
      </form>
    </div>

### 课时19：Create a Bootstrap Headline（使用Bootstrap创建一个头部标题）
现在，让我们从头开始练习我们的HTML, CSS 和 Bootstrap 技术。

我们将会搭建一个 jQuery playground，它也即将在我们接下来的 jQuery 课程中被投入使用。

    <h3 class="text-primary text-center">jQuery Playground </h3>

### 课时20：House our page within a Bootstrap Container Fluid Div（使用Bootstrap设置一个div容器为响应式的）
现在让我们确保页面里所有的内容都是响应式的。

让我们将 h3 元素放置于一个class属性为 container-fluid 的 div 元素中。

### 课时21：Create a Bootstrap Row（添加一个Bootstrap行容器）
现在将要为我们的内联元素创建一个 Bootstrap 行。

在 h3 标签下创建一个 div 元素，并且带有 class 属性 row 。

### 课时22：Split your Bootstrap Row（分割Bootstrap行容器）
既然我们已经有了一个 Bootstrap 行，让我们来把它分成两栏来放置我们的元素吧。

在你的行内添加两个 div 元素，每个都具有 col-xs-6 class 属性。

### 课时23：Create Bootstrap Wells（添加Bootstrap well容器）
Bootstrap 有一个 class 属性叫做 well，它的作用是为设定的列创造出一种视觉上的深度感（一种视觉上的效果，动手写代码体会一下）。

在你的每一个class为col-xs-6的div 元素中都嵌入一个带有 well class 属性的 div 元素。

### 课时24：Add Elements within your Bootstrap Wells（在Bootstrap well容器中加按钮）
现在我们已经在行内的每一列都嵌套了好几层 div 元素了。这已经足够了。现在让我们添加 button 元素吧。

在每一个 well div 元素下放置三个 button 元素。

### 课时25：Apply the Default Bootstrap Button Style（设定Bootstrap按钮的样式）
Bootstrap 还有一种属于按钮的 class 属性叫做 btn-default 。

为你的每一个 button 元素增加两个 class 属性: btn 和 btn-default 。

### 课时26：Create a Class to Target with jQuery Selectors （通过添加class成为jQuery的选择器）
并不是每一个 class 属性都是用于 CSS 的。 有些时候我们创建一些 class 只是为了更方便地在jQuery中选中这些元素。

为你的每一个 button 都添加 target class。

### 课时27：Add ID Attributes to Bootstrap Elements（为Bootstrap元素添加ID属性）
回忆一下，我们除了可以给元素增加 class 属性，还可以给你的每个元素增添一个 id 属性。

每一个指定元素的 id 都是唯一的，并且在每个页面中只能使用一次。

现在给我们每个包含 class well 的 div 元素一个唯一的 id。

记住，你可以像这样赋予一个元素 id：

    <div class="well" id="center-well">

### 课时28：Label Bootstrap Wells（为Bootstrap well添加标签）
让我们为我们的 wells 都标上它们的 id 吧。

在 left-well 之上，class为 col-xs-6 的 div 元素里面，添加一个文本为 #left-well 的 h4元素。

在 right-well 之上，class为 col-xs-6 的 div 元素里面，添加一个文本为 #right-well 的 h4元素。

### 课时29：Give Each Element a Unique ID（给每一个Bootstrap 按钮添加不同的ID）
我们也可以使用jQuery并通过每个按钮各自唯一的 id 来标识出它们。

给你的每一个按钮一个唯一的 id ，以 target1 为开始，target6 为结束。

### 课时30：Label Bootstrap Buttons（为Bootstrap按钮添加文本）
正如我们标注了每个 wells， 我们同样想要标注每一个按钮。

为你的每个 button 元素选择与其 id 选择器相同的文本。

### 课时31：Use Comments to Clarify Code（使用注释标签说明代码）
当我们开始使用jQuery，我们将修改HTML元素，但是实际上我们并不是直接在 HTML 文本中修改。

我们必须确保让每个人都知道，他们不应该直接修改此页面上这些代码。

请在你的 HTML 顶部加如下一段注释：Only change code above this line. 。

    <!--Only change code above this line. -->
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

































































