In HTML, a _frame_ is a way to include an HTML document in another HTML document. Two tags are used for frames, the older `<frame>` (deprecated for HTML5) and the new and shiny `<iframe>` for "inline frame". And while a `<frame>` is usually easy to recognize on the screen (such frames tend to have visible borders), an `<iframe>` can be anywhere. The AJAX code can make any part of the UI an iframe, and this is done fairly often.

The contents of an iframe are visible in the Inspect window as a normal part of the DOM tree.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/iframe1.png)

But, despite this view, for Selenium WebDriver the contents of a frame or iframe are not a part of a common DOM tree. Instead, the frame/iframe element itself is a part of the main DOM tree, but in that tree it has no subordinate elements. To find an element inside a frame and interact with it, your code must:

* Find the frame/iframe element
* _Switch to_ the frame
* Find the element within the frame

When WebDriver is switched to a frame, it operates on a separate DOM that contains the contents of the frame. WebDriver can not find any elements outside of the frame until it is switched back out.

If `driver` contains your WebDriver instance and `frameElement` contains the WebElement representing the frame/iframe, use the following call to switch to the frame:

```java
driver.switchTo().frame(frameElement);
```

To switch out of any frame into the main DOM (this call does not create any problems if WebDriver is already switched to the main DOM):

```java
driver.switchTo().defaultContent();
```

In your routine that switches into a frame, you need to find the frame first. But if WebDriver is already switched into this frame (or another frame), it can not find the frame. It is best practice to have a routine that works at all times in order avoid things breaking down after a code change down the line; so, in this case, switch out of any frames then find the frame. For example, the following code switches into the iframe with `id="contentFrame"`, which can be seen on the screenshot above.

```java
driver.switchTo().defaultContent();
driver.switchTo().frame(driver.findElement(By.id("contentframe")));
```

When you are inspecting the page, it might not be obvious whether an element belongs to an iframe. To see it, you can use the list of parent elements that is displayed in the lower part of the Inspect pane.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/iframe2.png)

In this example, the iframe parent is not immediately visible because the tree is too deep. But after clicking on ... at the left-hand side of the list of parent elements, we can find it. We can "mouse over" every entry to see the element it represents, and one of the entries in this case does represent an `iframe` element:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/iframe3.png)

We click on the entry to view the `iframe` element:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/iframe3.png)

Next: [[Tech: exceptions (error handling)]]