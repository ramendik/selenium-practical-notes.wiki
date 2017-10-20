A Web UI is intended solely for human use. But with continuous delivery and related approaches, a need arises to test the same UI often after minor changes and rebuilds. Human testing starts to take an inordinate amount of time and becomes extremely repetitive. This creates a need for automation, and the Selenium suite was created to answer that need. It interacts with a Web browser and simulates human actions.

While Selenium provides its own simple simulated browser, it is not a very reliable way of testing. Normally, we use Selenium to test with the same browsers that we need to support. 

A Web user interface consists of _elements_. When users do anything with the interface, they usually interact with some particular element. For example, if one clicks a button, the button is an element. But elements do not exist in isolation, and to interact with them automatically, you need to understand how elements are organized into a page "under the bonnet". 

[[Concept: the Document Object Model (DOM), elements, attributes]]

[[Concept: a first look at inspecting a page in a browser]]

[[Concept: "Macro recording" vs. Manual coding; introduction to resilience]]


Next: [[Concept: the Document Object Model (DOM), elements, attributes]]