# JavaScript
## What is it?
_JavaScript_ is a programming language. Even though the name contains _Java_, it has little to do with this programming language.

## Why should I care?
_JavaScript_ is the programming language of a Chrome Application. It is _JavaScript_ that is executed when we use the mouse or the keyboard to interact with our application.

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

The following is considered `false`:
**`undefined`, `null`, `0`, `NaN`, `""`**

### Objects
An _object_ in _JavaScript_ 

### Loading from an HTML5 page
A _JavaScript_ file is loaded from an HTML5 page using the _script_ element.

```HTML
<html>
  <head>
    <script type="text/javascript" src="background.js">Your browser does not support JavaScript</script>
  </head>
  <body>
  </body>
</html>
```

The _type_ attribute indicates the type of script. It is necessary to specify this because browsers support other script languages. Internet Explorer for example has its own types; JScript, and VBScript.

The _src_ attribute gives the name of the file that contains the _JavaScript_ source code. 

## Where can I find more information?
> [Mozilla JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)