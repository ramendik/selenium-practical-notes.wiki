As we need to automate repetitive tasks when testing a Web UI, a "macro recording" approach sounds interesting. There are ways to record human actions automatically and then execute them. Selenium IDE is the most famous example but there are other. more versatile toils.
 
However, this approach requires extra care and can fail. Such scripts are quick to develop – and then often break down (that is, fail to execute) as soon as there is a minor change in the UI. Sometimes a mere new build suffices to break them.

A "macro recorder" records the elements with thich the user has interacted. It can record them by their absolute position in the DOM - "first `<td>` element under second `<tr>` element under fourth `<table>` element..." and so on (for those familiar with XPath – this is the full canonical XPath to every element). The next build, for some reason, adds an additional element somewhere or moves one around – and the script fails.

Anther macro recorder might record the tag name and guess some combination of attributes – for example, id, or if id is absent, then class, and so on. But there is no guarantee that it chooses the attributes that will stay that way. For example, id is usually used by default if present, as it is unique in the DOM. However, in some cases (for example, in the Dojo toolkit) the id of elements can change every build. Also, in many cases the toolkit does not produce an id for an element and the class is not unique.

In manual development with Selenium WebDriver, you develop the code for the testing procedure. You need to work out ways of addressing elements that are most likely to stay unchanged. In many cases, the id (when present) is the correct way; and when reviewing the DOM manually it is easy to work out. `id="CloseDialogButton"` is likely to stay; `id="Dojox_Button_22"` is likely to change. 

Selenium code that is developed carefully can be _resilient_ to minor UI changes. When more major UI changes happen, sometimes you need to have a branch in the code depending on the version of the UI. But branches are harder to maintain and you would have to track the version of the UI in each tested environment manually. There are several ways to automate working with a changed UI, each of them can be more or less appropriate in any given situation. We shall cover them in the art section.

This is not to say that no macro recording approach is ever appropriate, of course. But recording vs manual coding needs to be a cost-benefit balance; "simpler development" does not equal "better". This particular documentation focises on manual coding.

Next: [[Tech: introduction]]