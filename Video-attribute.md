The **[Video]** attribute is used to trigger recording video for a single test marked with the [Test] Nunit attribute, therefore it can be applied on the test method level only. This attribute and its settings have priority over the **[WatchDog]** attribute and its settings applied on the class level.

The simplest usage of the **[Video]** attribute is shown below:

```cs
[Test]
[Video]
public void MyTest1()
{
    // your code here
}
```
or
```cs
[Test, Video]
public void MyTest2()
{
    // your code here
}
```
In the examples above, video will be recorded for each test separately according to the default settings (see below) and saved to the output folder. 

The **[Video]** attribute also has 2 optional properties:
* the ***Name*** property stands for assigning a custom output video file name for a particular test (by default, a test method's name is assigned);
* the ***Mode*** property is designed for specifying a video saving mode for a particular test. There are two possible values of a video saving mode for a test: `SaveMe.Always` (default value, video will be recorded and saved independently of the test result) and `SaveMe.OnlyWhenFailed` (video will be saved for failed and inconclusive tests only).

It is possible to specify all or any of these properties for each test method as well as none of them. Here are the examples of the properties usage:

```cs
[Test]
[Video(Name = "MyFavouriteTest", Mode = SaveMe.OnlyWhenFailed)]
public void MyTest3()
{
    // your code here
}

[Test, Video(Mode = SaveMe.Always)]
public void MyTest4()
{
    // your code here
}
```

See the [UsageMethodLevelExamples](https://github.com/endless-qa/nunit-test-video-recorder/blob/master/NunitVideoRecorder/NunitVideoRecorderExamples/UsageMethodLevelExamples.cs) file for more examples of the **[Video]** attribute usage.
