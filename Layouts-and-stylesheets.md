# LayoutAttribute

`[Layout]` allows specifying the path to a UXML file. The file will be
loaded automatically. A component can have a single `[Layout]` attribute. It can be
inherited from a parent class.

```c#
[Layout("Assets/LayoutOne.uxml")]
public class UIComponentWithLayout : UIComponent {}

public class UIComponentWithSameLayout : UIComponentWithLayout
{
    // Uses Assets/LayoutOne.uxml
}

[Layout("Assets/LayoutTwo.uxml")
public class UIComponentWithOverriddenLayout : UIComponentWithLayout
{
    // Uses Assets/LayoutTwo.uxml
}
```

### StylesheetAttribute

`[Stylesheet]` allows specifying paths to USS files. The files will be
loaded automatically. Unlike `[Layout]`, multiple `[Stylesheet]`
attributes can be used on a single UIComponent.

```c#
[Stylesheet("Assets/StylesheetOne.uss")]
[Stylesheet("Assets/StylesheetTwo.uss")]
public class UIComponentWithTwoStylesheets : UIComponent {}
        
[Stylesheet("Assets/StylesheetThree.uss")]
public class ChildComponent : UIComponentWithTwoStylesheets {}
```

Stylesheets will be applied to `ChildComponent` in the following order:
- `Assets/StylesheetOne.uss`
- `Assets/StylesheetTwo.uss`
- `Assets/StylesheetThree.uss`

This means that child components can override styles from their parents.

### RootClassAttribute

`[RootClass]` allows specifying the name of a class that will be added
to the root element of the UIComponent.

```css
/* Common.uss */

.root {
    background-color: #ff0000;
}
```
```c#
[Stylesheet("Common")]
[RootClass("root")]
public class UIComponentWithRootClass : UIComponent {}
```