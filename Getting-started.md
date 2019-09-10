In the getting started, we'll be making a simple PageObject for Google's search page


### 1. Declare PageObject
Start by declaring a PageObject using the `FindsByAttribute`. Both single items such as the `SearchBar` as multiple items are supported.
```csharp
public class GoogleSearch
{
    [FindsBy(How.Name, "q")] 
    public IWebElement SearchBar { get; set; } 

    [FindsBy(How.CssSelector, "ul > li > div.suggestions-inner-container")]
    public IEnumerable<IWebElement> Suggestions { get; set; }
}
```
### 2. Call InitElements
Initialize the PageObject using the `PageObjectFactory`
```csharp
webDriver.Url = "https://google.com";
var pageObjectFactory = new PageObjectFactory(webDriver);
var pageObject = new GoogleSearch();
pageObjectFactory.InitElements(pageObject);
```

### 3. Let's go!
The PageObject is now wired to Selenium's WebDriver and we can use it to write or read data
```csharp
pageObject.SearchBar.SendKeys("github");
```
will result in

![Google](https://i.imgur.com/JZy7lL2.png)