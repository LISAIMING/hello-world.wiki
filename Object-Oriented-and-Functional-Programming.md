### 课时1：Declare JavaScript Objects as Variables(Javascrip使用正则表达式选取空白字符)

在我们深入 面向对象编程之前 ，让我们先回顾一下Javascript的 对象（Object）

任务：给你的 motorBike 对象添加 wheels, engines 和 seats 属性，并且设置他们的数量。

    var motorBike = {
     "wheels":2,
      "engines":0,
      "seats":1
    };

### 课时2：Construct JavaScript Objects with Functions(Javascrip使用正则表达式选取空白字符)
除了上一种方法外，我们还可以使用构造函数来创建对象。

构造函数通常使用大写字母开头，以便把自己和其他普通函数区别开。

下面便是一个构造函数 了：

    var Car = function() {
      this.wheels = 4;
      this.engines = 1;
      this.seats = 1;
    };

在构造函数中，this 指向被此构造函数创建出来的对象。所以，当我们在构造函数 中写：

      this.wheels = 4;

这时，它创建出来的新对象将带有 wheels 属性，并且赋值为 4.

你可以认为构造函数描述了它所创建出来的对象。

让你的 MotorBike构造函数描述一个具有 wheels, engines 和 seats 属性的对象 ，并且为这些属性设置值。

    var MotorBike = function() {
      this.wheels = 2;
      this.engines = 0;
      this.seats = 1;
    };

### 课时2：Construct JavaScript Objects with Functions(Javascrip使用正则表达式选取空白字符)















