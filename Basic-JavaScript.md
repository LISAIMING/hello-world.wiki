##  课时1： Comment your JavaScript Code(JavaScript注释语句操作)
    // This is an in-line comment.
 
    /* This is a
    multi-line comment */

##  课时2： Declare JavaScript Variables(声明JavaScript变量)
在计算机科学中, data(数据)就是一切，因为它对于计算机的意义重大。JavaScript提供七种不同的data types(数据类型)，它们是**undefined（未定义）, null（空）, boolean（布尔型）, string（字符串）, symbol(符号), number（数字）, and object（对象）**。

举个栗子, 计算机能够分辨不同的数字, 例如数字 12和 strings，"12"和"dog", 或"123 cats", 都是字母的集合。 计算机能够精确地操作数字， 但是对于字符串却无能为力。

Variables（变量）允许计算机以一种动态的形式来存储和操作数据，通过操作指向数据的指针而不是数据本身来避免了内存泄露，以上的七种数据类型都可以存储到一个变量（variable）中。

Variables 非常类似于你在数学中使用的x,y变量, 这意味着它们都是以一个简单命名的名字来代替我们赋值给它的数据。计算机中的variables（变量）与数学中的变量不同的是，计算机可以在不同的时间存储不同类型的变量。

通过在变量的前面使用关键字var，我们告诉 JavaScript 来创建或者 declare（声明）一个变量,就像这样：
`var ourName;`

Variable（变量)的名字可以由数字、字母、$ 或者 _组成，但是不能包含空格或者以数字为首。

##  课时3： Storing Values with the Equal Operator(JavaScript使用=为变量赋值)
在JavaScript中，你可以通过assignment(分配)操作符把一个值存储到变量中。

赋值过程是从右到左进行的。所有 = 操作符右边的值都会被赋到左边的变量。
    myVar = 5;
    myNum = myVar;

##  课时4： Initializing Variables with the Equal Operator(JavaScript 使用=为变量赋初始值)
`var myVar = 0;`

##  课时5： Understanding Uninitialized Variables(理解JavaScript未定义变量)
当 JavaScript 中的变量被声明的时候，**程序内部会给它一个初始值 undefined**。当你对一个值为 undefined 的变量进行运算操作的时候，算出来的结果将会是 NaN，**NaN 的意思是 "Not a Number"**。当你用一个没有定义的变量来做字符串连接操作的时候，它会如实的输出"undefined"。

    var a;
    var b;
    var c;

    a = a + 1;//NAN
    b = b + 5;//NAN
    c = c + " String!";//'undefined string!'

## 课时6： Understanding Case Sensitivity in Variables(理解JavaScript变量的大小写敏感性)
使用 驼峰命名法来书写一个Javascript变量，在**驼峰命名法**中，变量名的第一个单词的首写字母小写，后面的单词的第一个字母大写。

`var thisVariableNameIsTooLong;`

## 课时7： Add Two Numbers with JavaScript(JavaScript加法运算)
JavaScript 中使用 + 号来让两个数字执行加法运算。  `myVar = 5 + 10;`

## 课时8： Subtract One Number from Another with JavaScript(JavaScript减法运算)
JavaScript 中使用 - 来做减法运算。  `myVar = 12 - 6;`

## 课时9： Divide One Number by Another with JavaScript(JavaScript乘法运算)
JavaScript 使用这个 * 符号来让两个数字相乘。  `myVar = 13 * 13;`

## 课时10： Multiply Two Numbers with JavaScript(JavaScript除法运算)
JavaScript 中使用 / 符号做除法运算。  `myVar = 16 / 2; `

## 课时11： Increment a Number with JavaScript(JavaScript自增运算++)
`i++`等效于`i = i + 1;`

## 课时12： Decrement a Number with JavaScript(JavaScript自减运算--)
`i--`等效于`i = i - 1;`

## 课时13： Create Decimal Numbers with JavaScript(JavaScript浮点数)
我们也可以把小数存储到变量中。小数也被称作[浮点数](https://zh.wikipedia.org/wiki/%E6%B5%AE%E7%82%B9%E6%95%B0) 。

## 课时14： Multiply Two Decimals with JavaScript(JavaScript小数乘法运算)
在 JavaScript 中，你也可以用小数进行计算，就像整数一样。  `var product = 2.0 * 5.0;`

## 课时15： Divide one Decimal by Another with JavaScript(JavaScript小数的除法运算)
`var quotient = 4.4 / 2.0;`

## 课时16： Finding a Remainder in JavaScript(JavaScript取余运算%)
在数学中，看一个数是奇数还是偶数，只需要看这个数除以2得到的余数是0还是1。
`var remainder = 17 % 2`

## 课时17： Assignment with Plus Equals(JavaScript+=赋值操作)
`myVar = myVar + 5;`等价于`myVar += 5; `

## 课时18： Assignment with Minus Equals(JavaScript-=赋值操作)
`myVar = myVar - 5;`等价于`myVar -= 5; `

## 课时19： Assignment with Times Equals(JavaScript*=赋值操作)
`myVar = myVar * 5;`等价于`myVar *= 5; `

## 课时20： Assignment with Divided by Equals(JavaScript/=赋值操作)
`myVar = myVar / 5;`等价于`myVar /= 5; `

## 课时21： Convert Celsius to Fahrenheit(JavaScript基本预算综合练习)
从Celsius摄氏度转换为Fahrenheit华氏度的算法是：摄氏度的温度乘于9除于5，再加上32。

创建一个变量 fahrenheit，然后计算出摄氏度对应的华氏度。
    
    function convert(celsius) {    
      var fahrenheit = celsius*9/5+32;  
        return fahrenheit;
    }
    
    convert(30);
 






















































































