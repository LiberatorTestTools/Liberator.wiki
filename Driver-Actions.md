## Actions #

Some things we need to do when automating tests require a more complex series of actions than just clicking on a link or finding a piece of text on a page. Selenium provides the Actions class to answer some of these cases. Some of the more popular uses have been abstracted into RatDriver, with more to follow.

## Hovering #

A common requirement on newer web pages is to hover over a menu, either to check it is displayed or to select a sub-element and then click on the menu. Selenium provides doesn't directly provide this ability, but with actions we can use the MoveToElement method to imitate the movement of the mouse over the menu element.

e.g., in Selenium we would use:

    actions.MoveToElement(element).Build().Perform();

In RatDriver, we have simply provided the HoverOverMenu method:

    IWebElement element = ratDriver.FindElement(By.Class("menu"));
    ratDriver.HoverOverMenu(element);

... or ...

    ratDriver.HoverOverMenu(By.Class("menu"));

Some menus require that the mouse is clicked before the menu displays, so the ClickAndHoverOverMenu method has been provided:

    IWebElement element = ratDriver.FindElement(By.Class("menu"));
    ratDriver.ClickAndHoverOverMenu(element);

... or ...

    ratDriver.ClickAndHoverOverMenu(By.Class("menu"));

Sometimes, clicking and holding a menu is what is required, for which another method is provided:

    IWebElement element = ratDriver.FindElement(By.Class("menu"));
    ratDriver.ClickAndHoldMenu(element);

... or ...

    ratDriver.ClickAndHoldMenu(By.Class("menu"));


## Contextual Menus #

Where a website has implemented a contextual click menu, or where a right click is required, this can easily be accessed from Selenium and therefore through RatDriver. Where the menu is itself a WebElement, we can then select from it as we would any other menu:

    IWebElement element = ratDriver.FindElement(By.Class("menu"));
    ratDriver.ClickContextualMenu(element);

... or ...

    ratDriver.ClickContextualMenu(By.Class("menu"));


## Double Clicks #

A double click can be simulated very simply:

    IWebElement element = ratDriver.FindElement(By.Class("item"));
    ratDriver.DoubleClick(element);

... or ...

    ratDriver.DoubleClick(By.Class("item"));

## Drag & Drop #

It is possible to drag and drop a web element on to another web element on websites using HTML5 and/or JavaScript