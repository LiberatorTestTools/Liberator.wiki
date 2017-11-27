## Switching to the Active Element #

If an element has focus, we can switch to it easily. If not element has focus, Selenium switches the focus to the body of the page.

    driver.SwitchToActiveWebElement();

## Switch to Window #

When using multiple windows, or dealing with popup window instances, we can navigate between them by name. We can get this name with a simple command and use it later:

    string title = driver.GetBrowserWindowTitle();
    // code here on a different window
    driver.SwitchToWindow(title);

Each page has a dynamically generated window handle. We can retrieve these with a simple command and then use them later in the test in place of the window name:

    var handle = driver.GetCurrentWindowHandle();
    // code here on a different window
    driver.SwitchToWindow(handle);

We can also get a list of the handles for all windows under the control of the currently selected driver.

    IEnumerable<string> windowHandles = driver.GetAllWindowHandles();

We can also allow us to check if a named window is open:
    
    var handle = driver.GetCurrentWindowHandle();
    // code here that might close
    bool open = driver.IsWindowOpen(handle);

## Frames #

Web pages sometimes utilise inline frames to embed another web document. They are a frequent stumbling block for the less experienced tester, as it is necessary to switch between them during testing. RatDriver supports switching to a frame by name, number, By locator or by an identified IWebElement:

    driver.SwitchToFrame(1);
    
    driver.SwitchToFrame("myFrame");
    
    driver.SwitchToFrame(By.CssSelector(".banking"));
    
    IWebElement element = driver.FindElementByCssSelector(".banking");
    driver.SwitchToFrame(element);

On occasion, iFrames encapsulate other iFrames, necessitating that we switch back by steps or to the body of the main document:

    driver.SwitchToParentFrame();
    
    driver.SwitchToDefaultContent();

## Alert Dialogs #

Browsers and websites will sometimes create alert dialogs. These can be handled by switching to them:

    driver.SwitchToAlertDialog();