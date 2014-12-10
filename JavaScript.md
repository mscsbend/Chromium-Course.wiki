<a name="top" />
* [What is it?](#what-is-it)
* [Why should I care?](#why-should-i-care)
* [Details](#details)
  + [Loading from an HTML5 Page](#loading-from-an-html5-page)
  + [Statements](#statements)
  + [Operators](#operators)
  + [Functions](#functions)
  + [Objects](#objects)
  + [Built-in Objects](#built-in-objects)
  + [Inheritance](#inheritance)
  + [Name Collision](#name-collision)
  + [Assignments](#assignments)
  + [Equality](#equality)
* [Where can I find more information?](#where-can-i-find-more-information)

## What is it?
> He sent dispatches to all parts of the kingdom, to each province in its own _script_ and to each people in their own _language_, proclaiming that every man should be ruler over his own household, using his native tongue.
> [Esther 1:22 NIV](https://www.biblegateway.com/passage/?search=Esther+1%3A22&version=NIV)

_JavaScript_ is a programming language. Even though the name contains _Java_, it has little to do with this programming language.

It was developed by Brendan Eich ([@BrendanEich](https://github.com/BrendanEich), [Blog](https://brendaneich.com/)) and first introduced as JavaScript in December of 1995. Brendan Eich was working for Netscape at the time. Netscape's strategy had been that dynamic content in web pages should be delivered as Java Applets, but Brendan Eich felt strongly that a programming language for non-programmers was needed.

He co-founded the [Mozilla Project](https://www.mozilla.org) and was it's CEO until April of 2014. Mozilla is known for developing the Firefox browser.

[top](#top)

## Why should I care?
_JavaScript_ is the programming language of a Chrome Application. It is _JavaScript_ that is executed when we use the mouse or the keyboard to interact with our application.

[top](#top)

## Details

### Loading from an HTML5 page
A _JavaScript_ file is loaded from an HTML5 page using the `script` element.

```HTML
<html>
  <head>
    <script type="text/javascript" src="background.js">Your browser does not support JavaScript</script>
  </head>
  <body>
  </body>
</html>
```

The `type` attribute indicates the type of script. It is necessary to specify this because browsers support other script languages. Internet Explorer for example has its own types; JScript, and VBScript.

The `src` attribute gives the name of the file that contains the _JavaScript_ source code. 

### Statements
_Statements_ describe things to do. Each statement is ended with a semi-colon (`;`). Multiple statements can be combined into a set of curly brackets `{}` called a block statement. A block statement is not ended with a semi-colon.

```JavaScript
statement1;
statement2;
{
  statement3;
  statement4;
}
```

_Please note that block statements do not provide a scope. In other languages such as Java, something inside curly brackets are considered private to that area, but this is not the case in JavaScript_

#### Variable Statement
Variables must be declared with the `var` keyword followed by the name of the variable. You can optionally also assign a value when you declare variables. Once declared, the `var` keyword must not be used.

```JavaScript
var some;
var other = 5;
other = 6;
```

Names of variables must not be one of the keywords or built-in global variables.

#### If...else Statement
The _if...else_ statement is used to execute some statements if a condition is `true` and something else if it is `false`.

```JavaScript
var a = 5;
if(a < 6) {
  statement1;
  statement2;
} else {
  statement3;
  statement4;
}
```

Since the variable `a` has the value `5` which is less than `6`, statements `statement1` and `statement2` will be executed.

The following values are considered `false`:
> `undefined`, `null`, `0`, `NaN`, `""`

Everything else is considered `true`.

#### For Statement
The _for_ statement creates a loop. The statement takes three _expressions_ separated by semicolon enclosed in parentheses followed by the statement to execute.

The first expression is the initial statement to execute.

Then comes a _condition_ that has to be `true` in order for the loop to continue.

The final expression is the statement to execute after each iteration of the loop.

```JavaScript
for(initialStatement; condition; afterIteration)
  loopStatement
```

So the order of execution is:

1. initialStatement
2. condition
3. loopStatement
4. afterIteration
5. condition

Steps 3-5 will be repeated as long as the condition is `true`. If the condition is initially `false`, they will not be executed at all.

Example:
```JavaScript
for(var i=1; i<10; i++) {
  console.log(i);
}
```

Outputs:
```
1
2
3
4
5
6
7
8
9
```

The `console` is a global object that can output information to the browser's log.

To see the log, use the JavaScript Console in Chrome browser developer tools. You open the console by pressing \<Ctrl+Shift+J\>.

### Operators
The **assignment operator** `=` is used to give a name to something. The name will be on the left side, and the thing to name will be on the right side. We have already seen the assignment operator used in the _variable statement_.

You can prefix the assignment operator with either another operator such as `+` as a shorthand:  
```javascript
var a = 1;
a += 5;
console.log(a);
```

The console output will be 6. `a += 5` is short for `a = a + 5`.

Arithmetic operators are plus (`+`), minus (`-`), multiply (`*`), divide (`/`), and remainder (`%`). You should be familiar with the first 4, but maybe not with remainder, so we will give that one a little more attention.

The remainder operator is used to find what is left after division. If you divide `9` by `2`, the result is `4` with a remainder of `1`. That is why we say the result is `4` and `1/2`. The remainder becomes the _numerator_ and the number we originally divided with; `2` becomes the _denominator_ of the remaining fraction.

Example:  
```javascript
var a = 9;
var remainder = 9 % 2;
console.log(remainder);
```

The console output becomes `1`.

This is very convenient to find out if a number is an _even_ or an _odd_ number for instance. Example:  
```javascript
var a = 9;
if(a % 2) {
  console.log(a + " is an odd number");
} else {
  console.log(a + " is an even number");
}
```

### Functions
Functions is a way of grouping statements together and giving the group a name. This is convenient if you want to execute the same statements from different areas of your application.

A function can be created in two different ways. Either as an expression or a declaration.

Expression:
```JavaScript
var log = function(argument) {
  console.log(argument);
}
```

Declaration:
```JavaScript
function log(argument) {
  console.log(argument);
}
```

### Objects
An _object_ in _JavaScript_ is a set of functions and set of variables grouped together with a name. We say that the functions defines the _behavior_, and the variables define the _state_ of the object.

One special thing in _JavaScript_ that is different from many other languages is that a _function_ is also an _object_. This means that you do cool stuff like passing a _function_ as an _argument_ to a _function_.

To create an object, you can just define it literally like this:  
```javascript
var person = {};
```

You can then add _variables_ and _functions_ to your _object_ like this:  
```javascript
person.name = "Palle Cogburn";
person.speak = function() {
  console.log("Hello, my name is " + this.name);
}
```

Then to call the `speak` function on the person object, you will write this:  
```javascript
person.speak();
```

Did you notice that I wrote `this.name` in the `speak` function? In _this_ case, `this` references the current _object_, so what is actually printed to the `console` looks like this:  
![Hello](javascript-example-1.png)

What if you want to create two people? You can create a function that returns an object like this:  
```javascript
var person = function(name) {
  var that = {
    name: name,
    speak: function() {
      console.log("Hello, my name is " + that.name);
    }
  };
  return that;
}
var person1 = person("Palle Cogburn");
var person2 = person("Dylan Cogburn");
person1.speak();
person2.speak();
```

The following is now printed to the console:  
![Two people saying hello](javascript-example-2.png)

Notice how I used `that` instead of `this`. In some cases `this` refers to the global scope. That makes it dangerous and it should be used with caution, or not at all.

If I had written the code like this:  
```javascript
var person = function(name) {
  this.name = name;
  this.speak = function() {
    console.log("Hello, my name is " + this.name);
  }
  return this;
}
var person1 = person("Palle Cogburn");
var person2 = person("Dylan Cogburn");
person1.speak();
person2.speak();
```

The result would have been:  
![Hello twice from the same person](javascript-example-3.png)

It is also possible to use the keyword `new` in front of a function call that returns an object like this:  
```javascript
var Person = function(name) {
  var that = {
    name: name,
    speak: function() {
      console.log("Hello, my name is " + that.name);
    }
  };
  return that;
}
var person1 = new Person("Palle Cogburn");
var person2 = new Person("Dylan Cogburn");
person1.speak();
person2.speak();
```

By convention the function name now starts with an upper-case letter.

Amazingly when we use the `new` keyword, we could have written the code like this:  
```javascript
var Person = function(name) {
  this.name = name;
  this.speak = function() {
      console.log("Hello, my name is " + this.name);
  }
}
var person1 = new Person("Palle Cogburn");
var person2 = new Person("Dylan Cogburn");
person1.speak();
person2.speak();
```

That works fine! The value of `this` is now the object being created, and not the global object. As I said, it is dangerous and confusing to use `this`. Just don't do it, it is not necessary. You need to know about this though in order to read and understand other peoples code.

[top](#top)

### Built-in Objects
Some objects are built into the language and belong to the _global_ scope. One of these is _Array_.

An _Array_ object can be constructed literally like this:  
```javascript
var months = [undefined
, "January", "February", "March"
, "April", "May", "June"
, "July", "August", "September"
, "October", "November", "December"];
```

You can also use the `new` keyword like this:  
```javascript
var months = new Array(undefined
, "January", "February", "March"
, "April", "May", "June"
, "July", "August", "September"
, "October", "November", "December");
```

An _Array_ has a `length` property that contains the _size_ of the _Array_, which is not necessarily the number of objects in the _Array_.

You can assign a value to a particular _index_ in the _Array_ like this:  
```javascript
months[12] = "December; the month of Christmas";
```

If you assign a value to an _index_ that is higher than the currently highest index, the _Array_ `length` increases and the _Array_ is expanded to include all the elements up to the new highest _index_.  
```javascript
var students = ["Peter", "John"];
console.log(students.length);
students[5] = "Matthew";
console.log(students.length);
```
![Students length](javascript-example-7.png)

When I said before that the _size_ of the _Array_ was not necessarily the same as the number of _objects_ in the _Array_ it is because the indexes that have not been assigned now contains `undefined` which is _not_ an object.

Since `undefined` is one of the _values_ that are considered `false`, you can write code such as this:  
```javascript
var students = ["Peter", "John"];
students[5] = "Matthew";
for(var i=0; i<students.length; i++) {
  var student = students[i];
  if(student) {
    console.log(student);
  }
}
```
![Check for undefined](javascript-example-8.png)

Did you notice in the _months_ array earlier, I assigned `undefined` to the first index. Indexes into an _Array_ start with `0`. This _Array_ is convenient to convert between month number and name like this:  
```javascript
for(var i=1; i<months.length; i++) {
  console.log(i + ": " + months[i]);
}
```
![Month numbers](javascript-example-9.png)

When you create an _Array_, if there is only one argument and that is a _Number_, it indicates the _size_ of the _Array_, and not the first element, but only if you use the `new` keyword to construct it like this:  
```javascript
var months = new Array(12);
console.log(months.length);
```
![Array initialized with size](javascript-example-10.png)

An _Array_ also has methods. One of these methods is `join`. It can be used to take all values in the array and put them together like this:  
```javascript
var pentateuch = ["Genesis", "Exodus", "Leviticus", "Numbers", "Deuteronomy"];
console.log(pentateuch.join("\n"));
```
![Joined array](javascript-example-11.png)

Other interesting methods of the _Array_ object are: `pop`, `push`, `shift`, `concat`, `contains`.
You can find the full description of the _Array_ object [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

To create an array from a _String_, you can use the `split` method of the _String_ object like this:  
```javascript
var pentateuch = "Genesis, Exodus, Leviticus, Numbers, Deuteronomy";
var pentateuchArray = pentateuch.split(", ");
console.log(pentateuchArray[0]);
console.log(pentateuchArray[3]);
```
![Split string](javascript-example-12.png)

You can create a _String_ literally as a number of characters enclosed in either a set of double-quotes or single-quotes like this:  
```javascript
var name = "Palle Cogburn";
var job = 'Software Developer';
```

Special characters in a _String_ can be encoded by setting a back-slash in front like this:  
```javascript
var danish = "P\u00E5 en \u00F8 gror \u04D5rter";
var english = "Peas grow on an island";
console.log("\""+danish+"\" \nmeans \""+english+"\"");
```
![Special characters](javascript-example-13.png)

In this way you can write characters like double-quotes with `\"`, line-breaks with `\n`, and even characters that are not part of the English alphabet with `\u`. The 4 characters following `\u` are the _unicode_ hexadecimal number. You can find all the defined characters [here](http://www.unicode.org/charts).

These sequences of characters starting with a back-slash are called _escape sequences_.

Like an _Array_ a _String_ object has a `length` property. It indicates the number of characters in the _String_. Note that this excludes escaped sequences like `\u00F8`:
```javascript
var danish = "P\u00E5 en \u00F8 gror \u04D5rter";
console.log(danish.length);
```
![String length](javascript-example-14.png)

You can find the full description of the _String_ object [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String).

[top](#top)

### Inheritance
Inheritance is used when you have an object, and you want to change it just a little. You will be creating a new object that has all the behavior and state of an existing one, but maybe one of the methods should do something different. The _functions_ of an _object_ are called _methods_.

Let's imagine that we want to create an object for a famous person. A famous person does also have a `speak` method, but they will speak more boastfully. Here is how you could do it:  

```javascript
var person = function(name) {
  var that = {
    name: name,
    speak: function() {
      console.log("Hello, my name is " + that.name);
    }
  }
  return that;
}
var famousPerson = function(name) {
  var that = person(name);
  var base = {
    speak: that.speak
  }
  that.speak = function() {
    base.speak();
    console.log("I am famous!");
  }
  return that;
}
var person1 = person("Palle Cogburn");
var person2 = famousPerson("Dylan Cogburn");
person1.speak();
person2.speak();
```

The result looks like this:  
![Hello from a famous person](javascript-example-4.png)

Notice how `base.speak` is assigned the `that.speak` value. This effectively means that it is a copy of that function. When `base.speak` is called inside the `speak` method of `that`, it calls this copy. You might think it could have been written like this instead:
```javascript
  that.speak = function() {
    that.speak();
    console.log("I am famous!");
  }
```

The result would have been this:  
![Error calling speak](javascript-example-5.png)

It is because it is actually calling itself instead of the `base` object. Since it can never get out, it throws an error.

The type of inheritance described here is called _functional inheritance_. There are other types of inheritance you can do in JavaScript, but they are generally more confusing and dangerous.

[top](#top)

### Name Collision
Your JavaScript code might just be a part of all the code running on one web page. It is therefore likely that you would have named some of your functions the same as something else. This will not work, because a declaration is only allowed once.

```javascript
var something = 1;

var something = function() {
  console.log("Something");
}

var result = something + 1;
console.log(result);
``` 

Imagine that one script file will set `something` to the value `1`. Another script file will define `something` as a function and the first file comes along and adds `1` to `something` and prints out the result. The output will be this, which is not what was expected:  
![Name collision](javascript-example-6.png)

You can avoid this by putting your code inside an _anonymous function declaration_ like this:
```javascript
(function() {
  // You code goes here
}());
```

Since the function doesn't have a name, there is no other code that can get to it.

[top](#top)

### Assignments
Look at the following code:  
```javascript
(function(){
  var a = 1;
  var b = a;
  b = 2;
  console.log(a);
}());
```

First the variable `a` is assigned the value `1`, then the variable `b` is assigned the value of `a`. We then assign the value `2` to `b`, and output `a`.

The console output is `1`.

Now look at this code:  
```javascript
(function(){
  var a = "1";
  var b = a;
  b = "2";
  console.log(a);
}());
```

First variable `a` gets assigned the `String` of `1`, the variable `b` gets assigned the value of `a`. We then assign the value `2` to `b`, and output `a`.

The console output is still `1`.

When you assign a value to a variable, you are really just giving the value a name, or a _reference_. When we assign the value of `a` to `b`, we are really just saying that `b` is another _name_ for `a`. When we then assign the value `2` to variable `b`, we are just saying that now `b` is the _name_ for `2`.

Now look at this code:  
```javascript
(function(){
  var a = {value: 1};
  var b = a;
  b.value = 2;
  console.log(a.value);
}());
```

Now the console output becomes `2`. Why?

Well, when we assign `a` to `b`, `b` becomes another _name_ for `a`, so when we assign `2` to `b.value` it is just another way of saying that `a.value` is `2`. Both `a` and `b` are just alternative _names_ or _references_ to the object that was initialized as `{value: 1}`.

Even experienced programmer will try to tell you that there is a difference between assigning primitive values such as `1` and assigning object values such as `{value: 1}`, but there isn't. Assignments in JavaScript are always by _reference_.

If we actually wanted `b` to be referencing another object that `a`, but with the same state and behavior, we can use the `create` method of `Object` like this:  
```javascript
(function(){
  var a = {value: 1};
  var b = Object.create(a);
  b.value = 2;
  console.log(a.value);
}());
```

Now the console output becomes `1`.

[top](#top)

### Equality
Sometimes you need to find out if two variables have the same value, or I should say whether they both _reference_ something that has the same value. Look at this code:  
```javascript
(function(){
  var a = {value: 1};
  var b = a;
  b.value = 2;
  if(a === b) {
    console.log("a and b are equal");
  } else {
    console.log("a and b are different");
  }
}());
```

We can use `===` to find out if two variables both _reference_ something that is equal. Now we need to be careful, because there really is a difference here between _value_ types and _reference_ types.

Look at this code:  
```javascript
(function(){
  var a = 1;
  var b = 1;
  if(a === b) {
    console.log("a and b are equal");
  } else {
    console.log("a and b are different");
  }
}());
```

The console output is `a and b are equal`. But we just learned that `a` and `b` in this case are _referencing_ two different things. They just _happen_ to have the same value.

This is because numbers, strings, and booleans are considered _value_ types when they are compared for equality. They are still _assigned_ by reference. 

Let's now compare two objects for equality:  
```javascript
(function(){
  var a = {value: 1};
  var b = {value: 1};
  if(a === b) {
    console.log("a and b are equal");
  } else {
    console.log("a and b are different");
  }
}());
```

The console output now says `a and b are different`.

This is quite confusing, and it can lead to errors in your code, if you don't understand this. _Make sure you get this_. Make up your own examples, and test them out.

The explanation is that `a` and `b` are _references_ to two _different_ objects that happen to have the same state and behavior. Objects _other than_ numbers, strings, and booleans are compared by _reference_, not _value_. Since `a` and `b` are _referencing_ two different objects, they are considered to be not equal.

But what if you really wanted to know if the objects have the same state and behavior? Well, you would have to examine them more closely. Look at this example:  
```javascript
(function(){
  var a = {value: 1};
  var b = {value: 1};
  for(var property in a) {
    if(a[property] === b[property]) {
      console.log("a." + property + " and b." + property + " are equal");
    } else {
      console.log("a." + property + " and b." + property + " are different");
    }
  }
}());
```

The console output will now be `a.value and b.value are equal`.

Now since properties of objects can be object also, this is not enough to compare any object. Look at this example:  
```javascript
(function(){
  var a = {value: 1, other: {value: 1}};
  var b = {value: 1, other: {value: 1}};
  for(var property in a) {
    if(a[property] === b[property]) {
      console.log("a." + property + " and b." + property + " are equal");
    } else {
      console.log("a." + property + " and b." + property + " are different");
    }
  }
}());
```

The variables `a` and `b` still look like they have exactly the same state, but the console output says:  
`a.value and b.value are equal`  
`a.other and b.other are different`

We can use something called _recursion_ to solve this problem. Look at this example:  
```javascript
if(!NSMscsbend) {
  var NSMscsbend = {};
}

NSMscsbend.equals = function(one, other) {
  var equals = function(one, other) {
    console.log("Comparing types");
    if(typeof(one) !== typeof(other)) {
      return false;
    }
    console.log("Comparing properties");
    var property;
    for(property in one) {
      console.log("Comparing " + property + " " + one[property] + 
        " with " + other[property]);
      if(other[property] === undefined) {
        console.log("Missing " + property);
        return false;
      }
      if(typeof(one[property]) !== typeof(other[property])) {
        return false;
      }
      if(typeof(one[property]) === "function") {
        console.log("We are only comparing state, not behavior");
        continue;
      }
      if(typeof(one[property]) === "object") {
        if(!equals(one[property], other[property]) || 
          !equals(other[property], one[property])) {
            return false;
        }
        continue;
      }
      if(one[property] !== other[property]) {
        return false;
      }
    }
    return true;
  }
  return equals(one, other) && equals(other, one);
};

(function(){
  var a = {value: 1, other: {value: 2}, something: function(){}};
  var b = {value: 1, other: {value: 2}, something: function(){}};
  if(NSMscsbend.equals(a, b)) {
    console.log("a and b are equal");
  } else {
    console.log("a and b are different");
  }
}());
```

Notice how there is an `equals` function inside the `NSMscsbend.equals` function. When we come across a property that is an object, we have to compare those two objects considering all their properties, so we call back into the same function.

If you need to compare two objects for equality, please consider if that is really what you need, or if your code can be written in a simpler way, it usually can. When testing your code it can be useful to know if two objects have the same state. We will look more at testing in the next chapter. 

[top](#top)

## Where can I find more information?
> [Mozilla JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)