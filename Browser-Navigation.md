## Navigating to a Specified Page #

A web page can be loaded by either a string variable or a URI object. The process waits until the page has been fully rendered before releasing the driver to its next command, waiting for the Domain Object Model for the page to have been loaded and that of the previous page to have been released.

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");

Using a URI is equally effective:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    Uri uri = new Uri("http://www.totallyratted.com", UriKind.Absolute);
    driver.NavigateToPage("http://www.totallyratted.com");

## Waiting ... #

All too frequently, a test will fail because it is running faster than the web server it is automating. Sometimes, despite all our best efforts, we are left with no choice by to wait for items or even pages to load. RatDriver provides a mechanism for waiting for an element up to a set timeout period:

    ratDriver.WaitForElementToLoad(By.ClassName(".box"));

    IWebElement element = driver.FindElementByClassName(".box");
    ratDriver.WaitForElementToLoad(element);

When needs arise, it is possible to wait for a page to load directly by using a WebElement from the previous page. Defining a web element that represents the firing page, we can test for up to the timeout period whether the element has gone stale:

    IWebElement element = ratDriver.FindElementByClassName("body");
    ratDriver.ClickLink(By.LinkText("Developments"));
    ratDriver.WaitForPageToLoad(element);

## Clicking a Link #

Clicking a link can be done by passing a WebElement:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    IWebElement element = driver.FindElementByLinkText("Developments");
    driver.ClickLink(element);

It can also be achieved using a By locator:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    driver.ClickLink(By.LinkText("Developments"));

RatDriver can also wait for a subsequent page to load after a click, waiting for the Domain Object Model for the previous page to become stale. This can be done by passing a WebElement to the method:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    IWebElement element = driver.FindElementByLinkText("Developments");
    driver.ClickLinkAndWait(element);

... or by passing a By locator:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    driver.ClickLinkAndWait(By.LinkText("Developments"));

## Clicking a Link With a Timer #

We can add a timer to a clicked link to detect whether the click has returned within a specified time period. This can be done with either using a By locator:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    RatClock clock = new RatClock();
    DateTime targetTime = clock.LaterBy(new TimeSpan(0, 0, 0, 10, 0));
    driver.ClickLink(By.LinkText("Developments"), clock);
    Assert.IsTrue(clock.IsNowBefore(targetTime));

... Or by passing a WebElement:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    IWebElement element = driver.FindElementByLinkText("Developments");
    RatClock clock = new RatClock();
    DateTime targetTime = clock.LaterBy(new TimeSpan(0, 0, 0, 10, 0));
    driver.ClickLink(element, clock);
    Assert.IsTrue(clock.IsNowBefore(targetTime));

## Clicking on Browser Buttons #

RatDriver can simulate the clicking on the Forward, Back & Refresh buttons of the browser. Each of these methods include an explicit wait for the unloading of the previous Domain Object Model:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    driver.ClickLink(By.LinkText("Developments"));
    driver.PressBackButton();
    driver.PressBackButton();
    driver.RefreshBrowser();

## Opening, Closing & Maximising Views #

Commands to open windows via Selenium act with respect to the settings in the host browser, so RatDriver calls them 'views'. If the browser is set to open tabs by default, then the command in RatDriver will open a tab view. Otherwise, it will open a window view:

    driver.OpenNewView();

We can also close the currently selected view:

    driver.CloseView();

Maximising the browser is simple enough in Selenium, but is even simpler in RatDriver:

    driver.MaximiseView();