To showcase the decisions that have to be made for an element search, we shall use the following example. We ned to click the radio button to select a configuration by name (for example, `test3desc`) from the table of configurations:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind1.png)

The table looks simple, but the underlying code for it turns out to be "anything but simple". When we use the Inspect mode, we see that the table code consists of two separate tables. The table (actually a `<div>` tag with a `<table>` tag inside it) with the class `gridxBody` contains the name and other columns, but not the radio buttons:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind2.png)

Separately, a `<div>` tag with class `gridxRowHeaderBody` contains the radio buttons only:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind3.png)

We need to find and click the radio button; clicking on the body of the row does not work. But the name of the configuration is not anywhere in the HTML code for the radio button:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind4.png)

Upon a closer look at the above screenshot we can see that the element containing the radio button (`<div>` with class `gridxRowHeaderRow`) has a `rowid` attribute. The name sounds like an identifier, so we can suppose that it is an identification of the row; therefore, the row with the name should have the same value (in this case, `rowid="63_64"`).

To verify this theory, we inspect the row with the name.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind5.png)

The theory is confirmed. We find that the element containing the row of the table (`<div>` with class `gridxRow`) has  the same identifier attribute, `rowid="63_64"`. However, this element contains the entire row, not just the name. Under it, we can find another `<div>` element with `title="test3name"`, the name we are looking for.

This information enables us to craft the search. But a proven unique id for the elements in this search is not available. Therefore, we find the container that includes the entire table. In this way, we exclude other possible elements with similar attributes or texts:

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/advfind5.png)

The id of this element is `dataGridIdnt`. The search code, with comments explaining it, follows:

```java
// Set the name to find. This name can be changed; the code works for any name that is in the table
String configName = "test3name";

// Find the element that contains the entire table
WebElement dataGrid = driver.findElement(By.id("dataGridIdnt"));

// Find the row element (<div> class gridxRow) that contains another <div> element with the 
//    title attribute containing the correct name.
// Note: if the name is not listed in the table, this search will throw an exception.
//    You can add exception processing and error logging.
WebElement gridxRow = dataGrid.findElement(By.xpath(".//div[contains(@class,'gridxRow') and .//div[@title='" + 
        configName + "']]"));

// Get the rowid from this gridxrow
String rowid = gridxRow.getAttribute("rowid");

// Find the gridxRowHeaderRow with the same rowid
WebElement gridxRowHeaderRow = dataGrid.findElement(By.xpath(".//div[contains(@class,'gridxRowHeaderRow') and @rowid='" + 
        rowid + "']"));

// click the radio button
gridxRowHeaderRow.click();
```

Next: [[Art: Debugging the failing click]]
