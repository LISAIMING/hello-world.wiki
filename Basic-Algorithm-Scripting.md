我们的算法挑战教你用程序员的思维去思考问题。

之前的挑战向你介绍了编程的概念。接下来的挑战，你将会用你学到的东西来解决开放性的问题。

算法挑战有点难度，有些挑战可能需要你花上几个小时来完成。你也许会沮丧，但是千万别放弃！

### 算法1：Algorithm Reverse a String(翻转字符串算法挑战)
先把字符串转化成数组，再借助数组的reverse方法翻转数组顺序，最后把数组转化成字符串。

Here are some helpful links:

[Global String Object](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String)

[String.prototype.split()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/split)

[Array.prototype.reverse()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)

[Array.prototype.join()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

    function reverseString(str) {
      var splitstring = str.split("").reverse().join("");
      return splitstring;
    }

    reverseString("hello");
    //splitstring ="olleh";

### 算法2：Factorialize a Number(阶乘算法挑战)
计算一个整数的阶乘

如果用字母n来代表一个整数，阶乘代表着所有小于或等于n的整数的乘积。

阶乘通常简写成 n!

例如: 5! = 1 * 2 * 3 * 4 * 5 = 120

Here are some helpful links:

[Arithmetic Operators](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators)

    function factorialize(num) {
      var sum = 1;
      for(i=num;i>0;i--){
        sum *= i;
      }
      return sum;
    }

    factorialize(5);

### 算法3：Check for Palindromes(回文算法挑战)
如果给定的字符串是回文，返回true，反之，返回false。

如果一个字符串忽略标点符号、大小写和空格，正着读和反着读一模一样，那么这个字符串就是palindrome(回文)。

注意你需要去掉字符串多余的标点符号和空格，然后把字符串转化成小写来验证此字符串是否为回文。

函数参数的值可以为"racecar"，"RaceCar"和"race CAR"。

Here are some helpful links:

[String.replace()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/replace)

[String.toLowerCase()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase)

    function palindrome(str) {
      var check = str.replace(/[|\,|\ |\_|\(|\)|\:|\-|\/|\.|]/g,"").toLowerCase().split("").reverse().join("");
       if(check == str.replace(/[|\,|\ |\_|\(|\)|\:|\-|\/|\.|]/g,"").toLowerCase()){
         return true;
       }
      return false;
    }

    palindrome("A man, a plan, a canal. Panama");

### 算法4：Find the Longest Word in a String (寻找最长的单词算法挑战)
找到提供的句子中最长的单词，并计算它的长度。

函数的返回值应该是一个数字。

Here are some helpful links:

[String.split()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/split)

[String.length](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/length)

    function findLongestWord(str) {
      var strr = str.split(" ").sort(function(a,b){
        return b.length - a.length;
      });
      return strr[0].length;
    }

    findLongestWord("The quick brown fox jumped over the lazy dog");

### 算法5：Title Case a Sentence(设置首字母大写算法挑战)
确保字符串的每个单词首字母都大写，其余部分小写。

像'the'和'of'这样的连接符同理。

Here are some helpful links:

[String.split()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/split)

[String.prototype.charAt()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/charAt)

[ String.prototype.slice()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/slice)

    function titleCase(str) {
      var strr = str.toLowerCase().split(" ");  
      for(i = 0;i < strr.length;i++){
        strr[i] = strr[i].charAt(0).toUpperCase() + strr[i].slice(1);
      }  
      return strr.join(" ");
    }

    titleCase("I'm a little tea pot");

### 算法6：Return Largest Numbers in Arrays(寻找数组中的最大值算法挑战)
右边大数组中包含了4个小数组，分别找到每个小数组中的最大值，然后把它们串联起来，形成一个新数组。

提示：你可以用for循环来迭代数组，并通过arr[i]的方式来访问数组的每个元素。

Here are some helpful links:

[Comparison Operators](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Comparison_Operators)

    function largestOfFour(arr) {
      var arrr = [];
      for(i = 0;i < arr.length;i++){
        arr[i].sort(function(a,b){
          return b - a;
        });
        arrr[i] = arr[i][0];
      }
      return arrr;
    }

    largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);

### 算法7：Confirm the Ending(确认末尾字符算法挑战)
检查一个字符串(str)是否以指定的字符串(target)结尾。

如果是，返回true;如果不是，返回false。

Here are some helpful links:

[String.substr()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/substr)

    function confirmEnding(str, target) {
      if(target == str.substr(-target.length)){
        return true;
      }
        return false;  
    }

    confirmEnding("He has to give me a new name", "name");

### 算法8：Repeat a string repeat a string (重复操作算法挑战)
重要的事情说3遍！

重复一个指定的字符串 num次，如果num是一个负数则返回一个空字符串。

Here are some helpful links:

[Global String Object](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String)

    function repeat(str, num) {
      var arr=[];
      for(i=0;i<num;i++){
        arr[i]=str;
      }
      return arr.join("");
    }

    repeat(3, 3);

### 算法9：Truncate a string (字符串截取算法挑战)
截断一个字符串！

如果字符串的长度比指定的参数num长，则把多余的部分用...来表示。

切记，插入到字符串尾部的三个点号也会计入字符串的长度。

但是，如果指定的参数num小于或等于3，则添加的三个点号不会计入字符串的长度。

Here are some helpful links:

[String.slice()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/slice)

    function truncate(str, num) {  
      if(num>3){
        if(str.length<=num){
          return str;
        }
        else return str.slice(0,num-3)+"...";
      }
      else return str.slice(0,num)+"...";
    }

    truncate("A-", 1);

### 算法10：Chunky Monkey(数组分割算法挑战)
把一个数组arr按照指定的数组大小size分割成若干个数组块。

例如:chunk([1,2,3,4],2)=[[1,2],[3,4]];

chunk([1,2,3,4,5],2)=[[1,2],[3,4],[5]];

Here are some helpful links:

[Array.push()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/push)

[Array.slice()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

    function chunk(arr, size) {
      var arrr = [];
      for(i=0;i<arr.length;i+=size){
       arrr.push(arr.slice(i,i+size));
      }
      return arrr;
    }

    chunk(["a", "b", "c", "d"], 1);

### 算法11：Slasher Flick(数组截断算法挑战)
返回一个数组被截断n个元素后还剩余的元素，截断从索引0开始。

Here are some helpful links:

[Array.splice()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)

[Array.slice()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

    function slasher(arr, howMany) {
      var arrr = [];
      arrr = arr.slice(howMany);
      return arrr;
    }

    slasher([1, 2, 3], 2);

### 算法12：Mutations(数组查询算法挑战)
如果数组第一个字符串元素包含了第二个字符串元素的所有字符，函数返回true。

举例，["hello", "Hello"]应该返回true，因为在忽略大小写的情况下，第二个字符串的所有字符都可以在第一个字符串找到。

["hello", "hey"]应该返回false，因为字符串"hello"并不包含字符"y"。

["Alien", "line"]应该返回true，因为"line"中所有字符都可以在"Alien"找到。

Here are some helpful links:

[String.indexOf()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf)

    function mutation(arr) {
      var a = arr[0].toLowerCase();
      var b = arr[1].toLowerCase();
      for(i=0;i<b.length;i++){
        var d = a.indexOf(b.split("")[i]);
        if(d==-1){
        return false;
      }  
      }
      return true;
    }

    mutation(["hello", "he"]);

### 算法13：Falsy Bouncer(删除数组中特定值算法挑战)
删除数组中的所有假值。

在JavaScript中，假值有false、null、0、""、undefined 和 NaN。

Here are some helpful links:

[Boolean Objects](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

[Array.filter()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

    function bouncer(arr) {
      return arr.filter(Boolean);
    }

    bouncer([7, "ate", "", false, 9]);

### 算法14：Seek and Destroy(去除数组中任意多个值算法挑战)
实现一个摧毁(destroyer)函数，第一个参数是待摧毁的数组，其余的参数是待摧毁的值。

Here are some helpful links:

[Arguments object](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Functions/arguments)

[Array.filter()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

    function destroyer(arr) {
      var a = [];
      for(i=1;i<arguments.length;i++){
      a.push(arguments[i]);
      }
      var b = arr.filter(function(item,index,array){
        return a.indexOf(item)<0;
      });
      return b;
    }

    destroyer([1, 2, 3, 1, 2, 3], 2, 3);

### 算法15：Where do I belong(数组排序并插入值算法挑战)
先给数组排序，然后找到指定的值在数组的位置，最后返回位置对应的索引。

举例：where([1,2,3,4], 1.5) 应该返回 1。因为1.5插入到数组[1,2,3,4]后变成[1,1.5,2,3,4]，而1.5对应的索引值就是1。

同理，where([20,3,5], 19) 应该返回 2。因为数组会先排序为 [3,5,20]，19插入到数组[3,5,20]后变成[3,5,19,20]，而19对应的索引值就是2。

Here are some helpful links:

[Array.sort()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

    function where(arr, num) {
      arr.push(num);
      arr.sort(function(a,b){
        return a - b;
      });  
      return arr.indexOf(num);
    }

    where([40, 60], 50);

### 算法16：Caesars Cipher(位移密码算法挑战)
下面我们来介绍风靡全球的凯撒密码Caesar cipher，又叫移位密码。

移位密码也就是密码中的字母会按照指定的数量来做移位。

一个常见的案例就是ROT13密码，字母会移位13个位置。由'A' ↔ 'N', 'B' ↔ 'O'，以此类推。

写一个ROT13函数，实现输入加密字符串，输出解密字符串。

所有的字母都是大写，不要转化任何非字母形式的字符(例如：空格，标点符号)，遇到这些特殊字符，跳过它们。

Here are some helpful links:

[String.charCodeAt()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt)

[String.fromCharCode()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode)

    function rot13(str) { 
       var a = null;
       var b = "";
       var _A= "A".charCodeAt(0);
       var _Z= "Z".charCodeAt(0);
       var mid=(_A+_Z)/2;
       for(var i=0;i<str.length;i++){
         a=str.charCodeAt(i);
         if(a>=_A && a<=mid){
           b += String.fromCharCode(a+13);
         }else if(a>mid && a<=_Z){
           b += String.fromCharCode(a-13);
         }else {
           b += String.fromCharCode(a);
         }
       }
       return b;
    }

    rot13("SERR PBQR PNZC");




































































































