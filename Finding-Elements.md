## Checking if an Element Exists #

It is often advantageous to check for the existence of an object before continuing with test execution. This is an immediate test, so it allows for quick changes in test flow. We can do this with a By locator:

    bool exists = driver.ElementExists(By.LinkText("Developments"));
    
... Or a WebElement from a Page Object:
    
    // from page object class:
    [FindsBy(How = How.LinkText, Using = "Developments")]
    IWebElement devElement { get; set; }
    
    // in the test class
    bool exists = driver.ElementExists(pageObject.devElement);

## Finding Elements #

Selenium's ability to locate elements provides the end user with a lot of power if wielded correctly. RatDriver uses these to answer a number of requirements. Each of the locator types used in Selenium are available.

    IWebElement element = driver.FindElementByClassName("carousel-inner");
    
    IWebElement element = driver.FindElementByCssSelector(".carousel.slide.img-responsive")
    
    IWebElement element = driver.FindElementById("carousel-example");
    
    IWebElement element = driver.FindElementByLinkText("Developments");
    
    IWebElement element = driver.FindElementByName("Developments");
    
    IWebElement element = driver.FindElementByPartialLinkText("Dev");
    
    IWebElement element = driver.FindElementByTag("li");
    
    IWebElement element = driver.FindElementByXPath(".//*[@id='carousel-example']");

We can also find a set of WebElements that share a By locator value. These return an IEnumerable collection of IWebElements, which the user can then cast as they wish in order to look into the collection. As with the single element finds, we have:

    IWebElement element = driver.FindElementsByClassName("tradewinds");
    
    IWebElement element = driver.FindElementsByCssSelector(".navbar-brand.tradewinds")
    
    IWebElement element = driver.FindElementsByLinkText("Read Details");
    
    IWebElement element = driver.FindElementsByPartialLinkText("Read");
    
    IWebElement element = driver.FindElementsByTag("li");
    
    IWebElement element = driver.FindElementsByXPath(".//*div/div");

We also have the ability to look inside a pareent object to find any subelements that share a By locator. The collection then holds any elements that are found under the parent. Here we use a found IWebElement, but we could as easily send in a parent object defined by a By locator:

    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByClassName("tradewinds", parent);
    
    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByCssSelector(".navbar-brand.tradewinds", parent)
    
    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByLinkText("Read Details", parent);
    
    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByPartialLinkText("Read", parent);
    
    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByTag("li", parent);
    
    IWebElement parent = driver.FindElementByClassName("body");
    IWebElement element = driver.FindSubElementsByXPath(".//*div/div", parent);

## Getting Attributes from Elements #

During tests, it is often useful to query a particular element and find out some of the HTML/CSS attributes that describe it. The following achieves this:

    IWebElement element = driver.FindElementById("carousel-example");
    string attribute = ratDriver.GetElementAttribute(element, "data-ride");

We can also send in a clock to assert that the result comes back in the timespan specified:

    RatClock clock = new RatClock();
    DateTime targetTime = clock.LaterBy(new TimeSpan(0, 0, 0, 10, 0));
    IWebElement element = driver.FindElementById("carousel-example");
    string attribute = ratDriver.GetElementAttribute(element, "data-ride", clock );


## Getting a Sub-Element by Attribute #

There are times when it becomes obvious that a web site design fails to meet the standards required for easy automation and the more simple of the By locators can only return collections instead of element. Assuming getting the elements properly named, or even better having an ID added to them, we have to gather the elements as a collection which can then queried for a particular attribute that is unique:

    IWebElement parent = driver.FindElementByClassName("body");

    IWebElement element = driver.ExtractElementFromCollectionByAttribute
    (parent, EnumLocatorType.TagName, "a", "innerText", "development");

The second line finds the parent object (body in the example). It then searches for all links in the body (TagName = "a") and from this collection of links, it selects the one that contains the text "developments".