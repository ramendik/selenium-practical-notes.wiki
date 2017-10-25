We have covered a number of tricks for searching for elusive elements. However, when an element is found, sometimes your troubles are not over.

The element appears to be found successfully. But you attempt to click it (`myElement.click()`) or interact with it in some other way, and that step suddenly produces an exception, despite manual interaction with the element working perfectly.

In this case, your investigation can follow a few lines. But first, ensure you have a screenshot of the browser when the exception happens. Your exception processing should include making a screenshot, but you can also temporarily add the code to take a screenshot right before the offending line. See [[Tech: scrteenshots]]. Also, ensure that you have a log of the full text of the exception.

* First, try adding a small wait. This is the universal rule of debugging Selenium tests - when something goes wrong, try adding a wait. The UI might be doing something "under the hood" for a second or two and so the element might not be clickable or the wrong element might be found, while everything seems fine fro manual inspection. Add a fixed 3 to 5 second wait; you can try placing it before clicking the element and before _finding_ the element. But if the wait does not help, don't forget to remove it.

* Has your code actually found the _right_ element? If the exception complains of the element being invisible or unclickable while in the screenshot it is in plain view, or if it includes screen coordinates that do not look right, possibly the wrong element is found. 

To check if you might have the wrong element, try logging the `outerHTML` attribute of the element, or even of the parent or grandparent of the element (`myElement.findElement(By.xpath("../..")).getAttribute("outerHTML")`). Compare the output to what you see when instecting the correct element. 

You can also review your search to ensure that it relied on a unique id. If the element itself does not have a unique id, try finding an ancestor element that does have one. While the value of the `id` attribute is supposed to be unique by specification, sometimes the specification is broken; to verify this, press **Ctrl+F** in the Inspect window and type the value of the id. if it is found more than once, check if any other find might also be the (complete) value of an id attribute.

* Does the element get derendered/re-created between the code finding it and clicking it? A `StaleElementReferenceException` usually happens in this case. Try adding a wait before searching for the element. 

* Is the element covered by some other transparent element or some such? In rare cases, it works out better if you use `Actions`, instead of `myElement.click()`, to click an element:

```java
Actions builder = new Actions(driver);
builder.moveToElement(myElement).perform();
```

[[Art: waiting]]