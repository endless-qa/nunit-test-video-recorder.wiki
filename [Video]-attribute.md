The **[Video]** attribute is applied to the test method level. This attribute and its settings affect the specific test (test method) only and have priority over the **[WatchDog]** attribute and its settings applied on the class level.

The simplest usage of the [Video] attribute is shown below:
```C#
[Test]
[Video(Name = "MyFavouriteTest", Mode = SaveMe.OnlyWhenFailed)]
public void MyTest1()
{
    // your code here
}

[Test, Video(Mode = SaveMe.Always)]
public void MyTest2()
{
    // your code here
}


[Test, Video]
public void MyTest3()
{
    // your code here
}
```

The **[Video]** attribute has 2 optional properties:
- the **Name** property stands for assigning a custom video file name for the particular test (instead of the test method name by default);
- the **Mode** property is designed for specifying the video saving mode for the particular test ("Always" (default) or "OnlyWhenFailed").
You are allowed to specify all or any of these properties for each test method as well as none of them. Here are the examples of the usage:
```C#
[Test]
[Video(Name = "MyFavouriteTest", Mode = SaveMe.OnlyWhenFailed)]
public void MyTest1()
{
    // your code here
}

[Test, Video(Mode = SaveMe.Always)]
public void MyTest2()
{
    // your code here
}


[Test, Video]
public void MyTest3()
{
    // your code here
}
```