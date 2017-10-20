While you can click on an element using the `WebElement.click()` method, a Web UI can require more complicated mouse actions, such as dragging and dropping. The Actions class provides a way to perform such mouse actions. You can also use the same class to send keys without specifying a particular element (useful in "press Escape" and similar scenarios).

You create the Actions objects in the following way:

```java
Actions builder = new Actions(driver);
```

Then you can execute any number actions by "daisy-chaining" them in a call to this builder object, endint with the `perform()` method. An example of daisy-chaining:

```java
Actions builder = new Actions(driver);
WebElement dragElement=driver.findElement(By.id(“element_to_drag”));
WebElement dropElement=driver.findElement(By.id(“target_element”));
builder.clickAndHold(dragElement).moveToElement(dropElement).release().perform();
```

Every method of the Actions class returns an Actions instance, so you can just call the next method from it. The example above performs a very common drag-and-drop operation, when an object is dragged onto another object.

You can find a list of Actions methods here: https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/interactions/Actions.html . Right-clicking is defined as "context click" in the list of methods; the rest should be clear.

Next: [[Tech: frames (and finding them)]]