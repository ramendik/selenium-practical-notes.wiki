To view the contents of the DOM and to see how particular UI elements are presented in the DOM, use the **Inspect** feature of your Web browser. Right-click the element that you are interested in and select **Inspect** (Chrome) or **Inspect Element** (Firefox).

If you have installed the Firebug extension in Firefox, an **Inspect with Firebug** option is available. It provides inspection of the same DOM with a different UI.

_Note: this wiki uses Inspect in Chrome for its examples._

When you see the inspected DOM, you can scroll it and hover over, or click, different parts; the browser will highlight the parts of the UI represented by these DOM elements. You can "expand" elements to see child (subordinate) elements.

For example, let us examine the Application Dashboard in IBM Application Performance Management (publicly available SaaS version as of October 2017).

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect1.png)

Let us examine the My Components panel under All My Applications. We right-click My Components and select Inspect.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect2.png)

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect3.png)

We can "mouse over" HTML elements in the Inspect pane and the corresponding Web elements are highlighted in the UI.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect4.png)

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect5.png)

The ▶ symbol means that there are elements under this element and they are not displayed (_collapsed_). By clicking the ▶ symbol, you can _expand_ an element, displaying its child elements.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect6.png)

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect7.png)

With all sorts of window sizes and trimming/scrolling issues, reading the DOM in the Inspect window can be tricky. So you can move the part that interests you into Notepad++:

* Find the top element for the interesting part. In this example, we use the My components pane again.
* Right-click the element and select Copy > OuterHTML

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect8.png)

In Notepad++ create a new document and Paste

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect9.png)

In the main menu of Notepad++, select Language > XML, then Plugins > XML Tools > Pretty print (XML only – with line breaks). You will get a well-arranged view of the required part of the DOM.

![](https://github.com/ramendik/selenium-practical-notes/blob/master/screenshots/apminspect10.png)

You can view sample videos to understand the Inspect tool better. For example:

* Brief overview of the tool https://www.youtube.com/watch?v=1l4xz1QQhew
* A more detailed guide https://www.youtube.com/watch?v=dlQrFFwAC_A

Most videos concentrate on Web design tasks, including CSS modification. We use the same tool to explore elements for Selenium.

Be careful when researching the UI to DOM relations. Sometimes elements overlap, with one "on top" of the other. Very often an element and its subordinate element with cover the same place but you need to find one or the other for testing needs (reading an attribute, etc). 

Inspect is a very useful feature and information from it is the basis for developing Selenium tests. However, sometimes the UI is so dynamic that what the code sees is not what you see in Inspect. 

The most common case concerns rendering times – when you manipulate something in the UI and see the result in the DOM "instantly", a small time (a second or so) actually passes as the DOM is rendered, and you don't notice this when working with the Inspect feature. But if your code manipulates the same thing and tried to find something in the DOM immediately, it gets the "still rendering" version of the DOM, which you never saw in Inspect. 

These and other similar "quirks" can cause a lot of frustration. We shall cover ways around them in the Art sections.

Next: [[Concept: "Macro recording" vs. Manual coding; introduction to resilience]]