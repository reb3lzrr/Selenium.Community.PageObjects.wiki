In the getting started, we'll be making a simple PageObject for Google's search page

### 1. Install NuGet package

Install [Selenium.Community.PageObjects](https://www.nuget.org/packages/Selenium.Community.PageObjects/) NuGet package

### 2. Declare PageObject

Start by creating a class which will act as your PageObject and mark its fields or properties with a `FindsByAttribute`. This attribute will tell the `PageObjectFactory` how the corresponding WebElements can be located, these members not need to be public, which increases encapsulation. 

Supported methods are finding by Id, Name, TagName, ClassName, CssSelector, LinkText, PartialLinkText or XPath. Custom implementations are supported by inheriting the `ByAttribute`. Members can be one of the following type

- `IWebElement`
- `IEnumerable<IWebElement>`, for more information see the [Single vs Multiple items](https://github.com/reb3lzrr/Selenium.Community.PageObjects/wiki/Single-vs-Multiple-items) wiki article
- `IWrapsElement` / `IEnumerable<IWrapsElement>`, for more information see the [Nested PageObjects](https://github.com/reb3lzrr/Selenium.Community.PageObjects/wiki/Nested-PageObjects) wiki article

```csharp
public class GoogleSearch
{
    [FindsBy(How.Name, "q")] 
    public IWebElement SearchBar { get; set; } 
    
    [FindsBy(How.CssSelector, "ul > li > div.suggestions-inner-container")]
    private IEnumerable<IWebElement> Suggestions { get; set; }
}
```

### 3. Call PageObjectFactory.InitElements()

Initialize the PageObject using the `PageObjectFactory`, the members decorated with the `FindsByAttruibute` will be wired to the desired element in the browser. 

```csharp
webDriver.Url = "https://google.com";
var pageObjectFactory = new PageObjectFactory(webDriver);
var pageObject = new GoogleSearch();
pageObjectFactory.InitElements(pageObject);
```

### 4. Let's go!

Use the PageObject; test, automate or whatever you desire without worrying about the infrastructure behind this PageObject.

```csharp
pageObject.SearchBar.SendKeys("github");
```

will result in

![Google](https://i.imgur.com/JZy7lL2.png)