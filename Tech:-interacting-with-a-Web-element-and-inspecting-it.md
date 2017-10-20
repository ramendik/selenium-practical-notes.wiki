## Interacting with an element: click, send keys

To interact with a Web UI element, first you need to find it. But after finding it, you want to do something with it. As expected, you use the methods of a `WebElement` object to interact with the corresponding element.

The two most common interactions are clicking an element (for example, a button) and sending keystrokes to it (for example, entering data into an input field).

To click an element, use the following WebElement method: `click()` . No parameters, no hassle. Just a click. (Actually, "no hassle" might not always be true, and something that "clicks" perfectly in a manual test might fail to click in code. We shall cover such tricky cases in the Art section).

To send keystrokes to an element, use another WebElement method, `sendKeys(CharSequence keysToSend)` . In the simplest case, `keysToSend` is a string. When the code runs, the exact equivalent of this string gets typed into the element.

But this is not always enough. For example, an input field might already have something in it. In this case we might want to send a Ctrl+A key sequence to it, so that the existing content is selected. Then we want to send the new content, which shall automatically overwrite the selected text.

But Ctrl+A can not be added to a simple string. (For old-timers: no, sub-0x1F ASCII codes are not the solution; also, they would not support something like Ctrl+Alt+A and that can be needed sometimes, too).

To support key presses that do not fit into a string, use the `Keys` type. `Keys` is an enum that contains constants for all the non-character keys. There is, for example, `Keys.ALT`, `Keys.CONTROL`, `Keys. ARROW_LEFT`, `Keys.ESCAPE`, `Keys.F1` and so on.

There is also a static method, `Keys.chord()` . It takes any amount of keys (`Keys` constants or characters) and creates a representation of pressing them all together. 

So, if we have found a username input element and want to enter the new username while erasing any old one present, the code is:

```java
username.sendKeys(Keys.chord(Keys.CONTROL, "a"));
username.sendKeys("testuser");
```

## Inspecting an element: reading its text, attributes, HTML code

When you have found an element, you might want to read the information in it. This information might be related to what the element displays on the screen, how it looks, or perhaps help identify an element among other elements (for example, the label of a button).

Elements can have information in attributes (`<span title="My Title"/>`) and in text that is inside the element (`<span>My Title</span>`). You can read all this information using the `WebElement` object.

* To get the text: `String getText()`
* To get the value of an attribute: `String getAttribute(String name)`

The `getAttribute()` method works for any attribute that is defined in the element. There are also some special attributes that are always present; an especially useful special attribute is called `outerHTML`

If you have a `WebElement `object, a call to its `getAttribute("outerHTML")` returns the complete HTML code (as present in the current page DOM) of the element and everything "under" it (all subordinated elements, text and so on). While you rarely neeed to process outerHTML in your automated test, this attribute is often very useful when developing and debugging code. If something should work according to what you see in the Inspect view in the browser, but is not working, it can mean that for some reason your code sees different content (for example, there is not enough time to render or the wrong element was found). To get a snapshot of what the code works with, get the outerHTML attribute and log it.

There are other special attributes; you can find the details at https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/WebElement.html#getAttribute-java.lang.String-

Sometimes you need to inspect the way the element looks. You can use the getCssValue() method of a WebElement object to do this: `String getCssValue(String propertyName)` 

The list of CSS properties is available here: https://www.w3schools.com/cssref/ . Shorthand properties are not returned (you can read "background-color" but not "background"). Colors are always returned as rgba values (for exampe, "rgba(0, 255, 0, 1)" if the HTML source code has "green").

Next: [[Tech: JavaScript execution]]
