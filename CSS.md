## What is it?
**CSS** stands for <b>C</b>ascading <b>S</b>tyle <b>S</b>heet. It specifies the layout, color, fonts, and spacing of the web elements in a web page.

## Why should I care?
**CSS** is also used to style the web pages of a Chrome Application.

You link the CSS file with the HTML file using the link element like this:
```html
<link rel="stylesheet" href="styles.css">
```

The link element must go inside the head element.

Since the link element can also be used for other things, we need to tell the browser that this is a link to a style sheet. That is done with the rel attribute.

The href attribute indicate the location of the CSS files. If it is in the same folder as the HTML file, you can just put the file name.

Each styling element in the CSS file starts with a comma-separated list of selectors, followed by a semicolon separated list of statements in curly brackets like this:

```css
selector[, selector...] {
  attribute: value;
  [attribute: value;]
  ...
}
```

Example
```css
* {
  font-family: sans-serif;
}
```

### Fonts
The `*` selector points to every element. In the example above we are setting the `font-family` for every element to `sans-serif`.

<p style="font-family: sans-serif">This text is in sans-serif</p>
<p style="font-family: serif">This text is in serif</p>

### Selectors
The selector is the pointer to elements in the HTML page.


## Where can I find more information?