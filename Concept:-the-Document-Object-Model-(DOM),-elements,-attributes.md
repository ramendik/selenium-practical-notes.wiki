In a browser, a Web page is rendered as a _Document Object Model_, or DOM. (It is originally an XML concept, and while sometimes HTML can be subtly different, we can normally view it as a kind of XML).

The DOM is a hierarchy of elements. For example, a table is a `<table>` element. It contains rows, `<tr>` elements. These, in turn, contain cells, represented by `<td>` elements.`

Every element usually has attributes. Attributes are named values, in the format `foo="bar"`. Separately, there can be text content directly inside an element. The following example shows an element with an attribute and text content:

```html
<button type="button">Click Me!</button>
```

The text content is usually (nut not always) the text that the attribute displays to the user. As for attributes, they can be anything, but two particular attributes are especially important: 

* The `id` attribute contains an identifier for this particular element. The identifier is supposed to be unique in the entire DOM for this particular page. For example, `id="this_unique_element"`
* The `class` attribute contains one or several identifiers that denote some form of classification of elements within the DOM. The exact class values depend on the way the DOM is developed. An element can have several class values separated by spaces. For example, `class="buttonText buttonInline otherClass"`

Neither id nor class is mandatory; there can be elements with both, any one, or neither attributes. 

Inside an element, there can be other elements. There can also be text inside an element.

Example: 

```html
<div class="ButtonOuter">
  <span id="Button1" class="ButtonInner ButtonText">Click Here</span>
</div>
```

(Note that the button does not actually have a <button> tag – this is quite common).

You can find a list of HTML element types online. However, in AJAX UIs, the element hierarchies are often much more complicated than any HTML examples you might find. Nested tables are normal. Extended use of generic elements like `<div>` and `<span>` is ubiquitious. Basically, it is not possible to guess elements just by looking at the UI. 

Moreover, the web page DOM is not the same as the page source. The page source often has complicated JavaScript and other scripted elements that are dynamically rendered into the DOM, sometimes on the client side, sometimes on the server side. For testing purposes, we look at the DOM, not at the source.

Importantly, the DOM is not static. As the user interacts with the UI, the DOM of a page often changes; a full page reload is not necessary for this. 

For example, when the user selects or clears a checkbox, the attributes of the corresponding element change. 

In a more complicated (and sometimes overlooked) example, if there are many rows in a scrollable table, not all of them are rendered into the DOM at once. Only the rows or currently seen on the screen an d perhaps a few more are in the DOM. When the user scrolls the table, newly visible rows are rendered into the DOM while other rows are removed from it. This improves the performance of the browser, but requires extra attention when an automated test needs to read the contents of the table. 

If you compare what you see in the DOM to an HTML manual, you will note that the way the elements look is often not really defined. This happens because the definition of how things look is left to the CSS layer. The browser correlates the values of the class attribute and other attributes to the values in CSS and determines how things look. Normally, WebDriver testing is not concerned with the CSS layer, but exceptions happen.

There are various toolkits that Web developers use to make AJAX UIs. Class values and many other things in a UI often depend on the toolkit. However, as Selenium testers, we deal with the resulting DOM not the original code.

Next: [[Concept: a first look at inspecting a page in a browser]]