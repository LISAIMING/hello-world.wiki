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

















































































































































































