## Cookies in Selenium #

Selenium includes the class Cookie, which can be declared with between two and five parameters. The name and value of the cookie are mandatory and the three further parameters are optional. The most basic cookie can be declared as follows:

    Cookie cookie = new Cookie("name", "value");

The third parameter is for the path value:

    Cookie cookie = new Cookie("name", "value", "/");

Adding an expiry date, we have the fourth parameter:

    Cookie cookie = new Cookie("name", "value", "/", DateTime.Now.AddMonths(1));

The final parameter is for the domain, although it is added before the path (a quirk due to the collision of common sense and good coding standards):

    Cookie cookie =
    new Cookie("cookie", "value", "totallyratted.com", "/", DateTime.Now.AddDays(1));

## Adding Cookies #

When testing browsers, it is advantageous to test how the settings within site cookies will affect the functionality of site. RatDriver can add cookies to the current domain using the underlying Selenium functionality.

In the most basic form, AddCookie is as follows:

    RatDriver<ChromeDriver> driver = new RatDriver<ChromeDriver>();
    driver.NavigateToPage("http://www.totallyratted.com");
    driver.AddCookie("cookie", "value");

We can also add a path, an expiry date and/or a domain:

    driver.AddCookie("cookie", "value");
    
    driver.AddCookie("cookie", "value", "/");
    
    driver.AddCookie("cookie", "value", "/", DateTime.Now.AddDays(1));
    
    driver.AddCookie("cookie", "value", "totallyratted.com", "/", DateTime.Now.AddDays(1));

... Or we can pass a cookie definition:

    Cookie cookie = new Cookie("name", "value");
    driver.AddCookie(cookie);

## Checking if a Cookie Exists #

RatDriver checks for the existence of a cookie by name:

    driver.CheckCookieExsts("name");

## Retrieving Cookies #

A cookie can be fetched by name:

    driver.GetCookieNamed("name");

Or retrieved all at once:

    driver.GetAllCookies();

## Replacing Cookies #

It isn't possible to edit the value of a cookie using the Selenium interface, so RatDriver replaces the existing cookie with one possessing the new value.

    driver.ReplaceCookie("cookie", "newVal");
    
    driver.ReplaceCookie("cookie", "newVal", "/");
    
    driver.ReplaceCookie("cookie", "newVal", "/", DateTime.Now.AddDays(1));
    
    driver.ReplaceCookie("cookie", "newVal", "totallyratted.com", "/", DateTime.Now.AddDays(1));


## Deleting Cookies #

Cookies can be deleted by name from the cookie jar:

    driver.DeleteCookieNamed("cookie");

Cookies can also be deleted by definition:

    Cookie cookie = new Cookie("name", "value");
    driver.AddCookie(cookie);
    driver.DeleteCookie(cookie);

Or they can all be deleted at once:

    driver.DeleteAllCookies();