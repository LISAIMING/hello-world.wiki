###   课时1： Comment your JavaScript Code(JavaScript注释语句操作)
    // This is an in-line comment.
 
    /* This is a
    multi-line comment */

###  课时2： Declare JavaScript Variables(声明JavaScript变量)
在计算机科学中, data(数据)就是一切，因为它对于计算机的意义重大。JavaScript提供七种不同的data types(数据类型)，它们是**undefined（未定义）, null（空）, boolean（布尔型）, string（字符串）, symbol(符号), number（数字）, and object（对象）**。

举个栗子, 计算机能够分辨不同的数字, 例如数字 12和 strings，"12"和"dog", 或"123 cats", 都是字母的集合。 计算机能够精确地操作数字， 但是对于字符串却无能为力。

Variables（变量）允许计算机以一种动态的形式来存储和操作数据，通过操作指向数据的指针而不是数据本身来避免了内存泄露，以上的七种数据类型都可以存储到一个变量（variable）中。

Variables 非常类似于你在数学中使用的x,y变量, 这意味着它们都是以一个简单命名的名字来代替我们赋值给它的数据。计算机中的variables（变量）与数学中的变量不同的是，计算机可以在不同的时间存储不同类型的变量。

通过在变量的前面使用关键字var，我们告诉 JavaScript 来创建或者 declare（声明）一个变量,就像这样：
`var ourName;`

Variable（变量)的名字可以由数字、字母、$ 或者 _组成，但是不能包含空格或者以数字为首。

###  课时3： Storing Values with the Equal Operator(JavaScript使用=为变量赋值)
在JavaScript中，你可以通过assignment(分配)操作符把一个值存储到变量中。

赋值过程是从右到左进行的。所有 = 操作符右边的值都会被赋到左边的变量。
    myVar = 5;
    myNum = myVar;

###  课时4： Initializing Variables with the Equal Operator(JavaScript 使用=为变量赋初始值)
`var myVar = 0;`

###  课时5： Understanding Uninitialized Variables(理解JavaScript未定义变量)
当 JavaScript 中的变量被声明的时候，**程序内部会给它一个初始值 undefined**。当你对一个值为 undefined 的变量进行运算操作的时候，算出来的结果将会是 NaN，**NaN 的意思是 "Not a Number"**。当你用一个没有定义的变量来做字符串连接操作的时候，它会如实的输出"undefined"。

    var a;
    var b;
    var c;

    a = a + 1;//NAN
    b = b + 5;//NAN
    c = c + " String!";//'undefined string!'

### 课时6： Understanding Case Sensitivity in Variables(理解JavaScript变量的大小写敏感性)
使用 驼峰命名法来书写一个Javascript变量，在**驼峰命名法**中，变量名的第一个单词的首写字母小写，后面的单词的第一个字母大写。

`var thisVariableNameIsTooLong;`

### 课时7： Add Two Numbers with JavaScript(JavaScript加法运算)
JavaScript 中使用 + 号来让两个数字执行加法运算。  `myVar = 5 + 10;`

### 课时8： Subtract One Number from Another with JavaScript(JavaScript减法运算)
JavaScript 中使用 - 来做减法运算。  `myVar = 12 - 6;`

### 课时9： Divide One Number by Another with JavaScript(JavaScript乘法运算)
JavaScript 使用这个 * 符号来让两个数字相乘。  `myVar = 13 * 13;`

### 课时10： Multiply Two Numbers with JavaScript(JavaScript除法运算)
JavaScript 中使用 / 符号做除法运算。  `myVar = 16 / 2; `

### 课时11： Increment a Number with JavaScript(JavaScript自增运算++)
`i++`等效于`i = i + 1;`

### 课时12： Decrement a Number with JavaScript(JavaScript自减运算--)
`i--`等效于`i = i - 1;`

### 课时13： Create Decimal Numbers with JavaScript(JavaScript浮点数)
我们也可以把小数存储到变量中。小数也被称作[浮点数](https://zh.wikipedia.org/wiki/%E6%B5%AE%E7%82%B9%E6%95%B0) 。

### 课时14： Multiply Two Decimals with JavaScript(JavaScript小数乘法运算)
在 JavaScript 中，你也可以用小数进行计算，就像整数一样。  `var product = 2.0 * 5.0;`

### 课时15： Divide one Decimal by Another with JavaScript(JavaScript小数的除法运算)
`var quotient = 4.4 / 2.0;`

### 课时16： Finding a Remainder in JavaScript(JavaScript取余运算%)
在数学中，看一个数是奇数还是偶数，只需要看这个数除以2得到的余数是0还是1。
`var remainder = 17 % 2`

### 课时17： Assignment with Plus Equals(JavaScript+=赋值操作)
`myVar = myVar + 5;`等价于`myVar += 5; `

### 课时18： Assignment with Minus Equals(JavaScript-=赋值操作)
`myVar = myVar - 5;`等价于`myVar -= 5; `

### 课时19： Assignment with Times Equals(JavaScript*=赋值操作)
`myVar = myVar * 5;`等价于`myVar *= 5; `

### 课时20： Assignment with Divided by Equals(JavaScript/=赋值操作)
`myVar = myVar / 5;`等价于`myVar /= 5; `

### 课时21： Convert Celsius to Fahrenheit(JavaScript基本预算综合练习)
从Celsius摄氏度转换为Fahrenheit华氏度的算法是：摄氏度的温度乘于9除于5，再加上32。

创建一个变量 fahrenheit，然后计算出摄氏度对应的华氏度。
    
    function convert(celsius) {    
      var fahrenheit = celsius*9/5+32;  
        return fahrenheit;
    }
    
    convert(30);
 
### 课时22： Declare String Variables(JavaScript声明字符串变量)
字符串是用单或双引号包裹起来的一连串的零个或多个字符。   `var myName = "your name";`

### 课时23： Escaping Literal Quotes in Strings(JavaScript转义字符串中的引号)
`var sampleStr = "Alan said, \"Peter is learning JavaScript\".";`

这标志着提醒 JavaScript 单引号或双引号并不是字符串的结尾，而是出现在字符串内的字符。所以，如果你要打印字符串到控制台，你将得到：

Alan said, "Peter is learning JavaScript".

### 课时24： Quoting Strings with Single Quotes(JavaScript使用单引号引用字符串)
当我们需要在字符串中使用与开头结尾相同的引号时，我们需要对引号进行转义。如果你有很多双引号的字符串，使用转义字符可能导致难以阅读。这时候可以使用单引号。

'This string has "double quotes" in it. And "probably" lots of them.'

### 课时25： Escape Sequences in Strings(JavaScript转义字符串中的特殊符号)
\\     \t    \b     \r    \n

反斜杠 制表符 退格符 回车符 换行符

### 课时26： Concatenating Strings with Plus Operator(JavaScript字符串连接方式)
在 JavaScript 中，当 + 操作符与 字符串 一起使用的时候，它被称作 连接 操作符。你可以通过和其他字符串连接 来创建一个新的字符串。
当心空格。连接操作不会添加两个字符串之外的空格，所以想加上空格的话，你需要自己在字符串里面添加。

`var myStr = "This is the start. " +"This is the end.";`

### 课时27： Concatenating Strings with the Plus Equals Operator (JavaScript+=连接字符串操作)
我们还可以使用 += 运算符来 连接 字符串到现有字符串的结尾。
    
    var myStr = "This is the first sentence. " ;
    myStr += "This is the second sentence." ;

### 课时28： Constructing Strings with Variables  (JavaScript使用变量连接字符串)
通过使用连接运算符 + ，你可以插入一个或多个变量来组成一个字符串。

    var myName = "lily";
    var myStr = "My name is " + myName + " and I am swell!";

### 课时29： Appending Variables to Strings  (JavaScript 追加变量到字符串上)
我们不仅可以创建出多行的字符串，还可以使用加等号(+=)运算符来追加变量到字符串上。

    var someAdjective;
    var myStr = "Learning to code is ";
    someAdjective = "wonderful";
    myStr += someAdjective;

### 课时30： Find the Length of a String  (JavaScript 获取字符串的长度)
    "Alan Peter".length; // 10
    var firstName = "Charles";//firstName.length=7
  
### 课时31： Use Bracket Notation to Find the First Character in a String (JavaScript 使用中括号获取字符串中的第一个字符)
[]叫中括号，{}叫大括号，()叫小括号。

JavaScript中只有字符串类型，没有字符类型。那么如何获取到字符串中的某个字符呢？

我们通过[索引] 来获得对应的字符。

大多数现代编程语言，如JavaScript，不同于人类从1开始计数。它们是从0开始计数，这被称为基于零的索引。

使用[索引]来得到变量 lastName 中的第一个字符，并赋给变量 firstLetterOfLastName:

    var lastName = "Lovelace";
    var firstLetterOfLastName = lastName[0];

### 课时32： Understand String Immutability (理解JavaScript字符串的不可变性)
在 JavaScript 中，字符串 的值是 不可变的，这意味着一旦字符串被创建就不能被改变。

    var myStr = "Bob";
    myStr = "Job";

### 课时33： Use Bracket Notation to Find the Nth Character in a String(JavaScript 使用中括号索引查找字符串中的第N个字符)
使用[索引]，把 lastName 变量的第三个字符赋值给 thirdLetterOfLastName:

    var lastName = "Lovelace";

    var thirdLetterOfLastName = lastName[2];

### 课时34： Use Bracket Notation to Find the Last Character in a String(JavaScript 使用中括号索引查找字符串中的最后一个字符)
使用 [索引] 来取得 lastName 变量中的最后一个字符:

    var lastName = "Lovelace";

    var lastLetterOfLastName = lastName[lastName.length - 1];

### 课时35：Word Blanks (Javascript 字符串操作综合训练)
    var result = "dog " + "big " +"ran "+"quickly ";
    result += "cat " + "little " +"hit "+"slowly ";

### 课时36：Store Multiple Values in one Variable using JavaScript Arrays (Javascript 数组操作)
使用数组，我们可以在一个地方存储多个数据。

    var myArray = [];
    myArray = ["string",3];

### 课时37：Nest one Array within Another Array (Javascript多维数组操作)
    myArray = [["apple",1],["apple",2]];

### 课时38：Access Array Data with Indexes (Javascrip使用索引查找数组中的数据)
我们可以像操作字符串一样通过数组索引[index]来访问数组中的数据。

    var myArray = [1,2,3];

    var myData = myArray[0];

### 课时39：Modify Array Data With Indexes(Javascrip使用索引修改数组中的数据)
与字符串的数据不可变不同，数组的数据是可变的，并且可以自由地改变。

    var ourArray = [3,2,1];
    ourArray[0] = 1; // ourArray等于 [1,2,1]

### 课时40：Access MultiDimensional Arrays With Indexes(Javascrip使用索引操作多维数组)
    var myArray = [[1,2,3], [4,5,6], [7,8,9], [[10,11,12], 13, 14]];

    var myData = myArray[2][1];//8

### 课时41：Manipulate Arrays With push(Javascrip push()函数追加数组数据)
.push() 接受把一个或多个参数，并把它“推”入到数组的末尾。

    var myArray = [["John", 23], ["cat", 2]];

    myArray.push(["dog",3]);

### 课时42：Manipulate Arrays With pop(Javascrip pop()函数弹出数组最后数据)
.pop() 函数用来“抛出”一个数组末尾的值。我们可以把这个“抛出”的值赋给一个变量存储起来。

    var myArray = [["John", 23], ["cat", 2]];

    var removedFromMyArray = myArray.pop();

### 课时43：Manipulate Arrays With shift (Javascrip shift()函数移出数组第一个数据)
 .shift() 函数移出 myArray 中的第一项，并把“移出”的值赋给 removedFromMyArray:

    var myArray = [["John", 23], ["dog", 3]];

    var removedFromMyArray = myArray.shift();

### 课时44：Manipulate Arrays With unshift (Javascrip shift()函数移出数组第一个数据)
.unshift() 函数用起来就像 .push() 函数一样, 但不是在数组的末尾添加元素，而是在数组的头部添加元素。

    var myArray = [["John", 23], ["dog", 3]];
    myArray.shift();
    myArray.unshift(["paul",35]);

### 课时45：Shopping List(Javascrip 创建购物清单实战案例)
    var myList =[["Chocolate Bar", 15],["banana",8],["meat",3],["milk",4],["rice",10]];

### 课时46：Write Reusable JavaScript with Functions (Javascrip 函数定义)
在 JavaScript 中，我们可以把代码的重复部分抽取出来，放到一个函数（functions）中:

    function functionName() {
      console.log("Hello World");
    }
    functionName();//通过函数名称functionName加上后面的小括号来调用这个函数

### 课时47：Passing Values to Functions with Arguments (Javascrip带参数函数定义)
函数的参数parameters在函数中充当占位符(也叫形参)的作用，参数可以为一个或多个。调用一个函数时所传入的参数为实参，实参决定着形参真正的值。简单理解：形参即形式、实参即内容。

    function testFun(param1, param2) {
      console.log(param1, param2);
    }
    testFun("Hello", "World");//在函数内部，param1 等于“Hello”，param2 等于“World”。请注意，testFun 函数可以多次调用，每次调用时传递的参数会决定形参的实际值。

### 课时48：Global Scope and Functions (Javascrip函数全局变量定义)
在 JavaScript 中， 作用域 涉及到变量的作用范围。在函数外定义的变量具有 全局 作用域。这意味着，具有全局作用域的变量可以在代码的任何地方被调用。

这些没有使用var关键字定义的变量，会被自动创建在全局作用域中，形成全局变量。当在代码其他地方无意间定义了一个变量，刚好变量名与全局变量相同，这时会产生意想不到的后果。因此你应该总是使用var关键字来声明你的变量。

    var myGlobal = 10;
    function fun1() {
      oopsGlobal = 5;
    }
    function fun2() {
      var output = "";
      if (typeof myGlobal != "undefined") {
        output += "myGlobal: " + myGlobal;
      }
      if (typeof oopsGlobal != "undefined") {
        output += " oopsGlobal: " + oopsGlobal;
      }
      console.log(output);
    }

### 课时49：Local Scope and Functions (Javascrip函数局部变量定义)
在一个函数内声明的变量，以及该函数的参数都是局部变量，意味着它们只在该函数内可见。

    function myTest() {
      var loc = "foo";
      console.log(loc);
    }
    myTest(); // "foo"
    console.log(loc); // "undefined"

### 课时50：Global vs Local Scope in Functions (Javascrip函数全局变量与局部变量差异)
一个程序中有可能具有相同名称的局部变量和全局变量。在这种情况下，局部变量将会优先于全局变量。

    var someVar = "Hat";
    function myFun() {
      var someVar = "Head";
      return someVar;
    }
函数 myFun 将会返回 "Head"，因为局部变量优先级更高。

### 课时51：Return a Value from a Function with Return(Javascrip函数使用return返回值)
我们可以把数据通过函数的参数来传入函数，也可以使用return语句把数据从一个函数中传出来。

    function plusThree(num) {
      return num + 3;
    }
    var answer = plusThree(5); // 8

### 课时52：Assignment with a Returned Value (Javascrip函数使用返回值进行赋值)
    var processed = 0;
    function process(num) {
      return (num + 3) / 5;
    }
    processed = process(7);

### 课时53：Stand in Line (Javascrip 队列)
在计算机科学中队列（queue）是一个抽象的数据结构，队列中的条目都是有秩序的。新的条目会被加到队列的末尾，旧的条目会从队列的头部被移出。

    function queue(arr, item) {
      arr.push(item);  
      return arr.shift();
    }
    var testArr = [1,2,3,4,5];
    console.log("Before: " + JSON.stringify(testArr));
    console.log(queue(testArr, 10)  ); 
    console.log("After: " + JSON.stringify(testArr));

### 课时55：Understanding Boolean Values(Javascrip布尔boolean数据类型)
布尔值要么是true 要么是false。Boolean 值绝不会写作被引号包裹起来的形式。字符串 的 "true" 和 "false" 不是布尔值，在 JavaScript 中也没有特殊含义。

    function welcomeToBooleans() {
    return true; // Change this line
    }

### 课时56：Use Conditional Logic with If Statements(Javascrip if语句)
If 语句用于在代码中做条件判断。关键字 if 告诉 JavaScript 在小括号中的条件为真的情况下去执行定义在大括号里面的代码。这种条件被称为 Boolean 条件，因为他们只可能是 true（真）或 false（假）。

当条件的计算结果为 true，程序执行大括号内的语句。当布尔条件的计算结果为 false，大括号内的代码将不会执行。

    function test (myCondition) {
    if (myCondition) {
     return "It was true";
    }
    return "It was false";
    }
    test(true);// returns "It was true"
    test(false); // returns "It was false"

### 课时57：Comparison with the Equality Operator(Javascrip等于比较运算符==)
在 JavaScript 中，有很多相互比较的操作。所有这些操作符都返回一个 true 或 false 值。

最基本的运算符是相等运算符：==。相等运算符比较两个值，如果它们是同等，返回 true，如果它们不等，返回 false。

    function equalityTest(myVal) {
    if (myVal == 10) {
     return "Equal";
    }
    return "Not Equal";
    }

### 课时58：Comparison with the Strict Equality Operator(Javascrip全等于比较运算符===)
全等（===）是相对于相等操作符（==）的一种操作符。与相等操作符不同的是全等比较严格，它会同时比较元素的值和 数据类型。

    function testStrict(val) {
      if (val===7) { 
        return "Equal";
      }
      return "Not Equal";
    }
    testStrict(10);

### 课时59：Comparison with the Inequality Operator(Javascrip不等于比较运算符!=)
    function testNotEqual(val) {
      if (val!=99) { 
        return "Not Equal";
      }
      return "Equal";
    }
    testNotEqual(10);

### 课时60：Comparison with the Strict Inequality Operator(Javascrip不全等于比较运算符!==)
    function testStrictNotEqual(val) {
      if (val!==17) {
        return "Not Equal";
      }
      return "Equal";
    }
    testStrictNotEqual(10);

### 课时61：Comparison with the Greater Than Operator(Javascrip大于比较运算符>)
使用大于运算符（>）来比较两个数字。如果大于运算符左边的数字大于右边的数字，将会返回 true。否则，它返回 false。

与相等运算符一样，大于运算符在比较的时候，会转换值的数据类型。

     5 > 3   // true
     7 > '3' // true
     2 > 3   // false
    '1' > 9  // false

### 课时62：Comparison with the Greater Than Or Equal To Operator(Javascrip大于等于比较运算符>=)
    function testGreaterOrEqual(val) {
      if (val>=20) {  
        return "20 or Over";
      } 
      if (val>=10) {  
        return "10 or Over";
      }
      return "9 or Under";
    }
    testGreaterOrEqual(10);

### 课时63：Comparison with the Less Than Operator(Javascrip小于比较运算符<)
    2 < 5  // true
    '3' < 7  // true
    5 < 5  // false
    3 < 2  // false
    '8' < 4  // false

### 课时64：Comparison with the Less Than Or Equal To Operator(Javascrip小于等于比较运算符<=)
    4 <= 5  // true
    '7' <= 7  // true
    5 <= 5  // true
    3 <= 2  // false
    '8' <= 4  // false

### 课时65：Comparisons with the Logical And Operator(Javascrip使用逻辑与运算符&&比较数值)
有时你需要在一次判断中做多个操作。当且仅当运算符的左边和右边都是 true，逻辑与 运算符（&&）才会返回 true。

    function testLogicalAnd(val) {
      if (val<=50 && val>=25) {
          return "Yes";
        } 
      return "No";
    }
    testLogicalAnd(10);

### 课时66：Comparisons with the Logical Or Operator(Javascrip使用逻辑或运算符||比较数值)
如果任何一个操作数是true，逻辑或 运算符 (||) 返回 true。反之，返回 false。

    function testLogicalOr(val) {
      if (val<10 || val>20) {
        return "Outside";
      }
      return "Inside";
    }
    testLogicalOr(15);

### 课时67：Introducing Else Statements(Javascrip else语句)
写一个else语句，当条件为假时执行相应的代码。

    function testElse(val) {
      var result = "";
      if (val > 5) {
        result = "Bigger than 5";
      } 
     else{
        result = "5 or Smaller";
      }
      return result; 
    }
    testElse(4);

### 课时68：Introducing Else Statements(Javascrip else语句)
如果你有多个条件语句，你可以通过else if语句把 if语句链起来。

    function testElseIf(val) {
      if (val > 10) {
        return "Greater than 10";
      }  
      else if (val < 5) {
        return "Smaller than 5";
      }else{
        return "Between 5 and 10";
      }    
    }
    testElseIf(7);

### 课时69：Logical Order in If Else Statements(Javascrip if、else if语句中代码的执行顺序)
在条件判断语句中，代码的执行顺序是从上到下，所以你需要考虑清楚先执行哪一句，后执行哪一句。

### 课时70：Chaining If Else Statements(Javascrip 同时使用if、else if 语句)
    if (condition1) {
      statement1
    } else if (condition2) {
      statement2
    } else if (condition3) {
      statement3
    . . .
    } else {
      statementN
    }

### 课时71：Golf Code(Javascrip逻辑运算综合实战)
    function golfScore(par, strokes) {
      if(strokes==1){
        return "Hole-in-one!";
      }else if(strokes<=par-2){
        return "Eagle";
      }else if(strokes==par-1){
        return "Birdie";
      }else if(strokes==par){
        return "Par";
      }else if(strokes==par + 1){
        return "Bogey";
      }else if(strokes==par + 2){
        return "Double Bogey";
      }else if(strokes>= par + 3){
        return "Go Home!";
      }
    }
    golfScore(5, 4);

### 课时72：Selecting from many options with Switch Statements(Javascrip使用switch语句进行多选项选择)
如果你有非常多的选项需要选择，可以使用switch语句。根据不同的参数值会匹配上不同的case分支，语句会从第一个匹配的case分支开始执行，直到碰到break就结束。

测试case 值使用严格等于，break关键字告诉javascript停止执行语句。如果没有break关键字，下一个语句会继续执行。

    function caseInSwitch(val) {
      var answer = "";
     switch(val){
       case 1:
         answer= "alpha";
         break;
       case 2:
         answer= "beta";
         break;
       case 3:
         answer= "gamma";
         break;
       case 4:
         answer= "delta";
         break;
     }
      return answer;  
    }

    caseInSwitch(1);

### 课时73：Adding a default option in Switch statements(Javascrip在switch语句中添加default语句)
在switch 语句中你可能无法用case来指定所有情况，这时你可以添加default语句。当再也找不到case匹配的时候default语句会执行，非常类似于if/else组合中的else语句。

default语句应该是最后一个case。

    function switchOfStuff(val) {
     var answer = "";
    switch(val){
      case "a":
        answer="apple";
        break;
      case "b":
        answer="bird";
        break;
      case "c":
        answer="cat";
        break;
      default:
        answer="stuff";
    }
    return answer;
    }
    switchOfStuff(1);

### 课时74：Multiple Identical Options in Switch Statements(Javascrip switch语句中的多个相同选项判断)
如果switch语句中的case分支的break 语句漏掉了，后面的 case语句会一直执行直到遇到break。如果你有多个输入值和输出值一样，可以试试下面的switch语句：

    switch(val) {
      case 1:
      case 2:
      case 3:
        result = "1, 2, or 3";
        break;
      case 4:
        result = "4 alone";
    }

### 课时75：Replacing If Else Chains with Switch(Javascrip使用switch语句替换串联的if、else if语句)
    function chainToSwitch(val) {
      var answer = "";
      if (val === "bob") {
        answer = "Marley";
      } else if (val === 42) {
        answer = "The Answer";
      } else if (val === 1) {
        answer = "There is no #1";
      } else if (val === 99) {
        answer = "Missed me by this much!";
      } else if (val === 7) {
        answer = "Ate Nine";
      }
      return answer;  
    }
    chainToSwitch(7);

    function chainToSwitch(val) {
      var answer = "";
      switch(val){
        case "bob":
          answer = "Marley";
          break;
        case 42:
          answer = "The Answer";
          break;
        case 1:
          answer = "There is no #1";
          break;
        case 99:
          answer = "Missed me by this much!";
          break;
        case 7:
          answer = "Ate Nine";
          break;
      }
      return answer;  
    }
    chainToSwitch(7);

### 课时76：Returning Boolean Values from Functions(Javascrip直接在函数中返回boolean值)
使用 if/else语句来做比较然后返回true或false已经成为大家的共识:

    function isLess(a, b) {
      if (a < b) {
        return true;
      } else {
        return false;
      }
    }

    isLess(10, 15);

因为=== 总是返回 true 或 false，所以我们可以直接返回比较的结果：

    function isLess(a, b) {  
        return a<b;
    }

    isLess(10, 15);

### 课时77：Return Early Pattern for Functions(Javascrip在函数中使用return跳出函数)
当代码执行到return语句时，函数返回一个结果就结束运行了，return后面的语句根本不会执行。

### 课时78：Counting Cards(Javascrip条件判断算法综合实战)
在赌场21点游戏中，玩家可以通过计算牌桌上已经发放的卡牌的高低值来让自己在游戏中保持优势，这就叫**21点算法**:

你需要写一个函数，实现21点算法，它根据参数 card的值来递增或递减变量count，函数返回一个由当前count和 "Bet"(count>0)或"Hold"(count<=0) 拼接的字符串。注意count和"Bet" 或 "Hold"应该用空格分开:

    var count = 0;
    function cc(card) {
      switch(card){
        case 2:
        case 3:
        case 4:
        case 5:
        case 6:
          count+=1;
          break;
        case 10:
        case "J":
        case "Q":
        case "K":
        case "A":
          count-=1;      
      }
      if(count>0){
        return count+" Bet";
      }else{
        return count+" Hold";
      }
    }

    cc(2); cc(3); cc(7); cc('K'); cc('A');

### 课时79：Build JavaScript Objects(Javascrip对象操作)
对象和数组很相似，数组是通过索引来访问和修改数据，对象是通过属性来访问和修改数据的。

    var cat = {
    "name": "Whiskers",
    "legs": 4,
    "tails": 1,
    "enemies": ["Water", "Dogs"]
    };

### 课时80：Accessing Objects Properties with the Dot Operator(Javascrip使用点操作符.读取对象属性)
有两种方式访问对象属性，一个是点操作符(.)，一个是中括号操作符([])。

当你知道属性的名称的时候，使用点操作符。

这是一个使用点操作符读取对象属性的例子：

    var myObj = {
    prop1: "val1",
    prop2: "val2"
    };
    var prop1val = myObj.prop1; // val1
    var prop2val = myObj.prop2; // val2

### 课时81：Accessing Objects Properties with Bracket Notation(Javascrip使用[]读取对象属性)
这是一个使用中括号操作符([])读取对象属性的例子：

    var myObj = {
    "Space Name": "Kirk",
    "More Space": "Spock"
    };
    myObj["Space Name"]; // Kirk
    myObj['More Space']; // Spock

### 课时82：Accessing Objects Properties with Variables(Javascrip使用变量访问对象属性)
中括号操作符的另一个使用方式是用变量来访问一个属性。当你需要遍历对象的属性列表或查表时，这种方式极为有用。

这有一个使用变量来访问属性的例子：

    var someProp = "propName";
    var myObj = {
    propName: "Some Value"
    }
    myObj[someProp]; // "Some Value"

当我们通过变量名访问属性的时候，不需要给变量名包裹引号。因为实际上我们使用的是变量的值，而不是变量的名称。

### 课时83：Updating Object Properties(Javascrip使用变量访问对象属性)
当你创建了一个对象后，你可以用点操作符或中括号操作符来更新对象的属性。

    var ourDog = {
    "name": "Camper",
    "legs": 4,
    "tails": 1,
    "friends": ["everything!"]
    };

让我们更改它的名称为 "Happy Camper"，这有两种方式来更新对象的name属性：

    ourDog.name = "Happy Camper";

    ourDog["name"] = "Happy Camper";

### 课时84：Add New Properties to a JavaScript Object(Javascrip给对象添加属性)
你也可以像更改属性一样给对象添加属性。

看看我们是如何给ourDog添加 "bark"属性：

    ourDog.bark = "bow-wow";

    ourDog["bark"] = "bow-wow";

### 课时85：Delete Properties from a JavaScript Object(Javascrip删除对象属性)
我们同样可以删除对象的属性，例如：

    delete ourDog.bark;

### 课时86：Using Objects for Lookups(Javascrip使用对象进行查找值)
对象和字典一样，可以用来存储**键/值对**。如果你的数据跟对象一样，你可以用对象来查找你想要的值，而不是使用switch或if/else语句。当你知道你的输入数据在某个范围时，这种查找方式极为有效。

这是简单的反向字母表：

    var alpha = {
    1:"Z",
    2:"Y",
    3:"X",
    4:"W",
    ...
    24:"C",
    25:"B",
    26:"A"
    };
    alpha[2]; // "Y"
    alpha[24]; // "C"

    var value = 2;
    alpha[value]; // "Y"

### 课时87：Testing Objects for Properties(Javascrip检查对象属性)
有时检查一个对象属性是否存在是非常有用的，我们可以用.hasOwnProperty(propname)方法来检查对象是否有该属性。如果有返回true，反之返回 false。

    var myObj = {
      gift: "pony",
      pet: "kitten",
      bed: "sleigh"
    };

    function checkObj(checkProp) {
      if(myObj.hasOwnProperty(checkProp)){
        return myObj[checkProp];
      }  
      return "Not Found";
    }

    checkObj("gift");

### 课时88：Manipulating Complex Objects(Javascrip检查对象属性)
JavaScript Object Notation 简称 JSON，它使用JavaScript对象的格式来存储数据。JSON是灵活的，因为它允许 数据结构 是 字符串，数字，布尔值，字符串，和 对象 的任意组合。

这里是一个JSON对象的示例：

    var ourMusic = [
    {
    "artist": "Daft Punk",
    "title": "Homework",
    "release_year": 1997,
    "formats": [ 
    "CD", 
    "Cassette", 
    "LP" ],
    "gold": true
    }
    ];

### 课时89：Accessing Nested Objects(Javascrip获取JSON属性值)
通过串联起来的点操作符或中括号操作符来访问JSON对象的嵌套属性。

    var myStorage = {
      "car": {
        "inside": {
          "glove box": "maps",
          "passenger seat": "crumbs"
         },
        "outside": {
          "trunk": "jack"
        }
      }
    };

    var gloveBoxContents = myStorage.car.inside["glove box"]; 

### 课时90：Accessing Nested Arrays(Javascrip获取JSON属性值)
正如我们在前面的例子所见，JSON对象可以嵌套对象和数组。与访问嵌套对象一样，用中括号操作符同样可以访问嵌套数组。

    var myPlants = [
      { 
        type: "flowers",
        list: [
          "rose",
          "tulip",
          "dandelion"
        ]
      },
      {
        type: "trees",
        list: [
          "fir",
          "pine",
          "birch"
        ]
      }  
    ];

    var secondTree = myPlants[1].list[1];

### 课时91：Iterate with JavaScript For Loops(Javascrip使用for语句循环迭代)
一个条件语句只能执行一次代码，而一个循环语句可以多次执行代码。

JavaScript 中最常见的循环就是“for循环”。

for循环中的三个表达式用分号隔开：

    for ([初始化]; [条件判断]; [计数器])

初始化语句只会在执行循环开始之前执行一次。它通常用于定义和设置你的循环变量。

条件判断语句会在每一轮循环的开始执行，只要条件判断为 true 就会继续执行循环。当条件为 false的时候，循环将停止执行。这意味着，如果条件在一开始就为 false，这个循环将不会执行。

计数器是在每一轮循环结束时执行，通常用于递增或递减。

    var myArray = [];
    for (var i = 1; i < 6; i++) {
      myArray.push(i);
    }

### 课时92：Iterate Odd Numbers With a For Loop(Javascrip使用for语句循环按奇数顺序迭代)
for循环可以按照我们指定的顺序来迭代，通过更改我们的 计数器，我们可以按照偶数顺序来迭代。

    var ourArray = [];
    for (var i = 0; i < 10; i += 2) {
    ourArray.push(i);
    }

### 课时93：Count Backwards With a For Loop(Javascrip使用for循环逆向迭代)
for循环也可以逆向迭代，只要我们定义好合适的条件。

为了能够从后往前两两倒数，我们需要改变我们的 初始化，条件判断 和 计数器。

    var ourArray = [];
    for (var i=10; i > 0; i-=2) {
    ourArray.push(i);
    }

### 课时94：Iterate Through an Array with a For Loop(Javascrip使用for循环迭代输出数组)
    var myArr = [ 2, 3, 4, 5, 6];
    var total = 0;
    for (var i = 0; i < myArr.length; i++) {
      total += myArr[i];
    }

### 课时95：Nesting For Loops(Javascrip 循环语句综合实战)
    function multiplyAll(arr) {
      var product = 1;
      for(var i=0;i<arr.length;i++){
        for(var j=0;j<arr[i].length;j++){
          product*=arr[i][j];
        }
      }
      return product;
    }

    multiplyAll([[1,2],[3,4],[5,6,7]]);

### 课时96：Iterate with JavaScript While Loops(Javascrip 循环语句综合实战)
另一种类型的 JavaScript 循环被称为while循环，因为它规定，当（while）条件为真，循环才会执行，反之不执行。

    var myArray = [];
    var i=0;
    while(i<5){
      myArray.push(i);
      i++;
    }

### 课时97：Profile Lookup(Javascrip使用循环语句查找通讯录)
我们有一个对象数组，里面存储着通讯录。

函数 lookUp 有两个预定义参数：firstName值和prop属性 。

函数将会检查通讯录是否存在一个联系人的firstName属性等于firstName值，还会检查对应联系人是否存在 prop属性。

如果它们都存在，函数返回prop属性对应的值。

如果firstName 值不存在，返回 "No such contact"。

如果prop 属性不存在，返回 "No such property"。

    var contacts = [
        {
            "firstName": "Akira",
            "lastName": "Laine",
            "number": "0543236543",
            "likes": ["Pizza", "Coding", "Brownie Points"]
        },
        {
            "firstName": "Harry",
            "lastName": "Potter",
            "number": "0994372684",
            "likes": ["Hogwarts", "Magic", "Hagrid"]
        },
        {
            "firstName": "Sherlock",
            "lastName": "Holmes",
            "number": "0487345643",
            "likes": ["Intriguing Cases", "Violin"]
        },
        {
            "firstName": "Kristian",
            "lastName": "Vos",
            "number": "unknown",
            "likes": ["Javascript", "Gaming", "Foxes"]
        }
    ];

    function lookUpProfile(firstName, prop){
        for(var i=0;i<contacts.length;i++){
          if(firstName==contacts[i].firstName){
            if(contacts[i].hasOwnProperty(prop)){
              return contacts[i][prop];
            }else{
              return "No such property";
            }
          }
        }
      return "No such contact";
    }

    lookUpProfile("Akira", "likes");

### 课时98：Generate Random Fractions with JavaScript(Javascrip使用random()生成随机小数)
计算机的行为只有两种：确定性和随机性。当你一步步地闯关来到这里就是确定行为，当你随意点了个链接就来到这里就是随机行为。

而随机数最适合用来创建这种随机行为。

Math.random()用来生成一个在0(包括0)到1(不包括1)之间的随机小数，因此Math.random()可能返回0但绝不会返回1。

    function randomFraction() {
      return Math.random();
    }

### 课时99：Generate Random Whole Numbers with JavaScript(Javascrip使用random()生成随机数)
生成随机小数很棒，但随机数更有用的地方在于生成随机整数。

1、用 Math.random() 生成一个随机小数。
2、把这个随机小数乘以 20。
3、用 Math.floor() 向下取整 获得它最近的整数。

记住 Math.random() 永远不会返回 1。同时因为我们是在用 Math.floor() 向下取整，所以最终我们获得的结果不可能有 20。这确保了我们获得了一个在0到19之间的整数。

把操作连缀起来，代码类似于下面：

    Math.floor(Math.random() * 20);

我们先调用 Math.random()，把它的结果乘以20，然后把上一步的结果传给 Math.floor()，最终通过向下取整获得最近的整数。

    var randomNumberBetween0and19 = Math.floor(Math.random() * 20);

    function randomWholeNum() {
      return Math.floor(Math.random() * 10);
    }

### 课时100：Generate Random Whole Numbers within a Range(Javascrip使用random()在一个范围内生成随机数)
我们之前生成的随机数是在0到某个数之间，现在我们要生成的随机数是在两个指定的数之间。

我们需要定义一个最小值和一个最大值。

下面是我们将要使用的方法，仔细看看并尝试理解这行代码到底在干嘛：

    Math.floor(Math.random() * (max - min + 1)) + min

创建一个叫randomRange的函数，参数为myMin和myMax，返回一个在myMin(包括myMin)和myMax(包括myMax)之间的随机数:

    function randomRange(myMin, myMax) {
    return Math.floor(Math.random() * (myMax - myMin + 1)) + myMin;
    }

    var myRandom = randomRange(5, 15);

### 课时101：Sift through Text with Regular Expressions(Javascrip使用正则表达式操作字符串)
Regular expressions 正则表达式被用来根据某种匹配模式来寻找strings中的某些单词。

举例：如果我们想要找到字符串The dog chased the cat中单词 the，我们可以使用下面的正则表达式: /the/gi

我们可以把这个正则表达式分成几段：

/ 是这个正则表达式的头部

the 是我们想要匹配的模式

/ 是这个正则表达式的尾部

g 代表着 global(全局)，意味着返回所有的匹配而不仅仅是第一个。

i 代表着忽略大小写，意思是当我们寻找匹配的字符串的时候忽略掉字母的大小写。

    var testString = "Ada Lovelace and Charles Babbage designed the first computer and the software that would have run on it.";

    var expressionToGetSoftware = /software/gi;
    var softwareCount = testString.match(expressionToGetSoftware).length;

    var expression = /and/gi;  // Change this Line

    var andCount = testString.match(expression).length;

### 课时102：Find Numbers with Regular Expressions(Javascrip使用正则表达式选取数值)
我们可以在正则表达式中使用特殊选择器来选取特殊类型的值。

特殊选择器中的一种就是数字选择器\d，意思是被用来获取一个字符串的数字。

在JavaScript中, 数字选择器类似于: /\d/g。

在选择器后面添加一个加号标记(+)，例如：/\d+/g，它允许这个正则表达式匹配一个或更多数字。

    var testString = "There are 3 cats but 4 dogs.";

    var expression = /\d+/g;  // Change this line

    var digitCount = testString.match(expression).length;

### 课时103：Find Whitespace with Regular Expressions(Javascrip使用正则表达式选取空白字符)
我们也可以使用正则表达式选择器 \s 来选择一个字符串中的空白。

空白字符有 " " (空格符)、\r (回车符)、\n (换行符)、\t (制表符) 和 \f (换页符)。

空白正则表达式类似于：`/\s+/g`
     
    var testString = "How many spaces are there in this sentence?";

    var expression = /\s+/g; 

    var spaceCount = testString.match(expression).length;

### 课时104：Invert Regular Expression Matches with JavaScript(Javascrip使用正则表达式选取空白字符)
你可以用正则表达式选择器的大写版本 来转化任何匹配。

举个例子：\s 匹配任何空白字符，\S 匹配任何非空白字符。

    var testString = "How many non-space characters are there in this sentence?";

    var expression = /\S/g;  

    var nonSpaceCount = testString.match(expression).length;































































