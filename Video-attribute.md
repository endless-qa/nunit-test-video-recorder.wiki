The **[Video]** attribute is applied to the test method level. This attribute and its settings affect the specific test (test method) only and have priority over the **[WatchDog]** attribute and its settings applied on the class level.

The simplest usage of the [Video] attribute is shown below:

```csharp
[Test]
[Video]
public void MyTest1()
{
    // your code here
}
```