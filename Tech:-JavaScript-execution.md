JavaScript is a powerful tool that is normally used from inside the source of a dynamic Web page. However, it can also be used from Selenium. A JavaScript script can do something that would be awkward or impossible to do through keyboard and mouse controls. A common use for JavaScript execution in Selenium code is control scrolling.

To use JavaScript, you must first cast the `WebDriver` object as `JavascriptExecutor`:

```java
JavascriptExecutor jse = (JavascriptExecutor) driver;
```

You can then use `JavascriptExecutor` to execute any JavaScript script using the following method:

```java
java.lang.Object executeScript(java.lang.String script, java.lang.Object... args)
```

`script` is the script, while the optional `args` are arguments that can be a few things. The most interesting type of argument is `WebElement` . By passing a WebElement argument, you can apply a JavaScript operation to a particular element.

For example, the following method scrolls any Web element into view. You can use this method before clicking the element if it can sometimes be scrolled out of view when you find it.

```java
	public static void scrollIntoView(WebElement element) throws Exception {
		JavascriptExecutor jse = (JavascriptExecutor) driver;
		jse.executeScript("arguments[0].scrollIntoView(true);", element);
	}
```

(It is best to pause for a second after this method as the scroll might take a bit of time to render).

If the script returns a value, this value can be retrieved from the return value of the `executeScript` method. The following example detects the scroll height and the client height (that is, the height of the window in which the scrolling happens) of a scrollable element:

```java
long scrollHeight = (Long)jse.executeScript("return arguments[0].scrollHeight;", scrollableElement);
long clientHeight = (Long)jse.executeScript("return arguments[0].clientHeight;", scrollableElement);
```

You can also use JavaScript scripts to set dynamic properties of Web elements, including the current scroll position, as in the following example:

```java
long scrollPos = 0;
jse.executeScript(";arguments[0].scrollTop = " + scrollPos + ";",scrollableElement);
```

You cam find more details here: https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/JavascriptExecutor.html

Next: [[Tech: mouse and keyboard actions]]