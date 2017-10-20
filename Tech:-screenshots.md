In a number of cases, you might want to have a screenshot of the browser that is being controlled by WebDriver. Most commonly, test suites capture screenshots when an error happens, whether it is a WebDriver exception or some kind of UI error detected by test logic.

The `WebDriver` class provides a `getScreenshotAs()` method that can return a current screenshot. The following code saves a screenshot to a file:

```java
File snapshotTempFile = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(snapshotTempFile, new File(fileName));
```

Here, driver is a `WebDriver` instance and `fileName` is a `String` containing the fully qualified name of the file with a PNG extension.

Next: [[Tech: waits]]