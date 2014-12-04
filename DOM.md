<a name="top" />
* [What is it?](#what-is-it)
* [Why should I care?](#why-should-i-care)
* [Details](#details)
  + [Select Elements](#select-elements)
  + [Add elements](#add-elements)
  + [Reacting to events](#reacting-to-events)
  + [The canvas element](#the-canvas-element)
  + [Slow operations](#slow-operations)
* [Where can I find more information?](#where-can-i-find-more-information)

## What is it?
> We did this, not because we do not have the right to such help, but in order to offer ourselves as a _model_ for you to imitate.
> [2 Thessalonians 3:9 NIV](https://www.biblegateway.com/passage/?search=2%20Thessalonians+3:9&version=NIV)

<b>DOM</b> is an abbreviation for <b>D</b>ocument <b>O</b>bject <b>M</b>odel. An _HTML5_ web page or _document_ has _elements_. Each of these elements map to a particular _JavaScript_ _object_. Each of these _objects_ have _properties_ and _methods_.

[top](#top)
## Why should I care?
This model of the HTML document makes it possible to react to user actions like mouse clicks, and key strokes. We can change the model based on decisions the program makes, and change element content, attribute values, and CSS styles.  
[top](#top)
## Details
### Select Elements
To find a specific element in the document, use the `querySelector` method. This method exists on the `Element` object, which means that you can call it on any _element_ in the document or on the `document` object itself.

When you create a new _JavaScript wep app_ in _CDE_ there is an example of this in the `main.js` file:  
```javascript
var element = document.querySelector("#greeting");
element.innerText = "Hello, world!";
```

It calls the `querySelector` method on `document` with the argument \"#greeting\". This will return the first _element_ that is a _child element_ of `document` with an `id` attribute with the value `greeting`. Next the `innerText` property of this element is set to the value \"Hello, world!\".

The `index.html` file looks like this:  
```html
<!DOCTYPE html>

<html>
<head>
  <title>MyFirstProject</title>

  <link rel="stylesheet" href="styles.css">
</head>

<body>
  <div id="greeting"></div>

  <script src="main.js"></script> 
</body>
</html>
```

Notice that there is a `div` element with the `id` attribute set to "greeting".

When you run this example, you will see that the _content_ of the `div` element which was empty to begin with now contains _Hello, world!_:  
![Hello, world\!](dom-1.png)

Right-click on the `div` element, and select _Inspect element_ from the menu:  
![Inspect element](dom-2.png)

Notice that the actual content of the `div` element is different from the content of the `index.html` file:  
![Inspect element](dom-3.png)

The argument to the `querySelector` method is a _CSS Selector_, so anything that can be a _CSS Selector_ can be used as argument. Here are some examples:  
> Element with `id` attribute value of "name": `"#name"`  
> Element with `class` attribute value of "hidden": `".hidden"`  
> An `input` element with `type` attribute value of "text": `"input[type='text']"` 
> An element that is a child of a `div` element: `"div *"` 

To find all elements that match rather than only the first one, use the `querySelectorAll` method. It returns a collection of matching elements.

[top](#top)
### Add elements
To add elements, you first need to create them in the `document` with the `createElement` method. The argument to the `createElement` method is the name of the element.  
To create text content, use the `createTextNode` method of `document`. Use the `appendChild` method of the _element_ to add something as the last _node_ in the list of _child nodes_.

Here is an example that will put a `p` element in the `body` element:  
```javascript
(function(){
  var p = document.createElement("p");
  var text = document.createTextNode("Here is some text");
  p.appendChild(text);
  var body = document.querySelector("body");
  body.appendChild(p);
}());
```

![Creating a paragraph](dom-4.png)

You could also have set the `innerText` property of the `p` element instead, like this:  
```javascript
(function(){
  var p = document.createElement("p");
  p.innerText = "Here is some text";
  var body = document.querySelector("body");
  body.appendChild(p);
}());
```

Perhaps you don't want to append the new element, but rather put it as the first child. You can do that by first locating the first child using the `firstChild` property of the element, and then use the `insertBefore` method like this:  
```javascript
(function(){
  var p = document.createElement("p");
  p.innerText = "Here is some text";
  var body = document.querySelector("body");
  if(body.hasChildNodes()) {
    var first = body.firstChild;
    body.insertBefore(p, first);
  } else {
    body.appendChild(p);
  }
}());
```
![Creating a paragraph as the first body child](dom-5.png)

Notice how the code first checks to see if there are any children using the `hasChildNodes`. We could also have written it this way:  
```javascript
(function(){
  var p = document.createElement("p");
  p.innerText = "Here is some text";
  var body = document.querySelector("body");
  var first = body.firstChild;
  if(first) {
    body.insertBefore(p, first);
  } else {
    body.appendChild(p);
  }
}());
```

[top](#top)
### Reacting to events
Call the `addEventListener` method on any element object. When the event occurs, the function you specify as argument will be called, like this:  
```javascript
(function(){
  window.addEventListener("load", function() {
    var p = document.createElement("p");
    var text = document.createTextNode("Here is some text");
    p.appendChild(text);
    var body = document.querySelector("body");
    body.appendChild(p);
  });
}());
```

In this example, we added a function to be called when the _Window_ object is done loading the _document_. The `addEventListener` method can be called multiple times, and every function that is added will be called in turn when the event occurs, so we could have done this:  
```javascript
(function(){
  var load = function() {
    var p = document.createElement("p");
    var text = document.createTextNode("Here is some text");
    p.appendChild(text);
    var body = document.querySelector("body");
    body.appendChild(p);
  }
  var loadMore = function() {
    var p = document.createElement("p");
    var text = document.createTextNode("Here is some more text");
    p.appendChild(text);
    var body = document.querySelector("body");
    body.appendChild(p);
  }
  window.addEventListener("load", load);
  window.addEventListener("load", loadMore);
}());
```

The resulting page will look like this in the browser:  
![Multiple event listeners](dom-6.png)

[top](#top)
### The canvas element
The `canvas` element can be used to draw text and images. We will use it in this example to draw a playing card. The web page will look like this:  
![Playing card](dom-7.png)


[top](#top)
### Slow operations
Sometimes you might want to do something that takes a long time, and you want to give the user the option to regret starting the operation by clicking a _Cancel_ button.

Take a look at the following HTML document:  
```html
<!DOCTYPE html>

<html>
  <head>
    <title>Progress</title>
    <link rel="stylesheet" href="styles.css">
    <script src="main.js"></script>
  </head>

  <body>
    <div id="result">0</div>
    <form>
      <input id="calculate" type="button" value="+ 5" />
    </form>
  </body>
</html>
```

It will look like this in the browser:  
![The +5 calculation]()


[top](#top)
## Where can I find more information?
[top](#top)