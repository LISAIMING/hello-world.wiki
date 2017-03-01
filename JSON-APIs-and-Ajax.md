### 课时1：Trigger Click Events with jQuery（通过jQuery来绑定点击事件）
我们来看一下函数 $(document).ready() 干了些什么。

这个函数中的代码只会在我们的页面加载时候运行一次，确保执行js之前页面所有的dom已经准备就绪。

任务：给"Get Message"按钮绑定一个点击事件。

我们先在$(document).ready()函数中增加一个click事件。

    $("#getMessage").on("click", function(){

    });

完整代码：

    <script>
      $(document).ready(function() {
        $("#getMessage").on("click", function(){

    });
      });
    </script>

    <div class="container-fluid">
      <div class = "row text-center">
        <h2>Cat Photo Finder</h2>
      </div>
      <div class = "row text-center">
        <div class = "col-xs-12 well message">
          The message will go here
        </div>
      </div>
      <div class = "row text-center">
        <div class = "col-xs-12">
          <button id = "getMessage" class = "btn btn-primary">
            Get Message
          </button>
        </div>
      </div>
    </div>

### 课时2：Change Text with Click Events（通过点击事件来更改文本）
当我们点击按钮时，我们可以更新HTML页面

任务：点击"Get Message"按钮，将class为message 的元素的文本改为：“Here is the message”。

为此在我们的点击事件中加入如下代码：

    $(".message").html("Here is the message");

### 课时3：Get JSON with the jQuery getJSON Method （使用jQuery getJSON方法获取JSON）
当你需要根据服务器返回的数据来动态改变页面的时候，应用程序接口(API)就派上用场了。

记住，API——应用程序接口(Application Programming Interface)是计算机之间相互交流沟通的工具。

许多网站的应用程序接口(API)都是通过一种称为JSON格式的数据来传输的，JSON 是 JavaScript Object Notation的简写。

其实如果你曾经创建过JS对象的话，你就已经使用了这种数据格式，JSON是一种非常简洁的数据格式。

它通常表现为了两种形式，一种为单个对象，一种为多个对象

单个对象类似于：
{name:'盖伦',advantage:'单挑无敌'}

多个对象类似于：
[{name:'盖伦',advantage:'单挑无敌'},{name:'诺克',advantage:'上单霸主'}]

每个对象属性和属性值的组合就是我们经常听到的"键值对(key-value pairs)"。

让我们从之前的猫图API拿取数据吧。

你应该在你的点击事件中加入如下的代码：

    $.getJSON("/json/cats.json", function(json) {
      $(".message").html(JSON.stringify(json));
    });

在这之后，点击"Get Message"按钮。你的Ajax函数将把文字"The message will go here"替换成此从FreeCodeCam的猫图API中获得的原始JSON数据。


### 课时4：Convert JSON Data to HTML （转换JSON数据到HTML）
好了，我们已经从JSON API中获得了数据，现在把它们展现到我们的HTML页面中吧。

这里，我们使用.forEach()函数来循环遍历JSON数据写到htmll变量中。

首先我们定义一个HTML变量，
    var html = ""; 。

然后，我们使用.forEach()函数来循环遍历JSON数据写到html变量中，最后把html变量显示到我们的页面中。

    json.forEach(function(val) {
      var keys = Object.keys(val);
     html += "<div class = 'cat'>";
      keys.forEach(function(key) {
        html += "<b>" + key + "</b>: " + val[key] + "<br>";
      });
      html += "</div><br>";
    });

完整代码：

    <script>
      $(document).ready(function() {
        $("#getMessage").on("click", function() {
          $.getJSON("/json/cats.json", function(json) {
            var html = "";
            json.forEach(function(val) {
      var keys = Object.keys(val);
      html += "<div class = 'cat'>";
      keys.forEach(function(key) {
        html += "<b>" + key + "</b>: " + val[key] + "<br>";
      });
      html += "</div><br>";
    });
            $(".message").html(html);
          });
        });
      });
    </script>

    <div class="container-fluid">
      <div class = "row text-center">
        <h2>Cat Photo Finder</h2>
      </div>
      <div class = "row text-center">
        <div class = "col-xs-12 well message">
          The message will go here
       </div>
      </div>
      <div class = "row text-center">
        <div class = "col-xs-12">
          <button id = "getMessage" class = "btn btn-primary">
            Get Message
          </button>
        </div>
      </div>
    </div>

get message:

    id: 0
    imageLink: /images/funny-cat.jpg
    codeNames: Juggernaut,Mrs. Wallace,Buttercup

    id: 1
    imageLink: /images/grumpy-cat.jpg
    codeNames: Oscar,Scrooge,Tyrion

    id: 2
    imageLink: /images/mischievous-cat.jpg
    codeNames: The Doctor,Loki,Joker










































































