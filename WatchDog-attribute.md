

The **[WatchDog]** attribute is used to define the global rules of recording video for all tests in a specific class marked with the [TestFixture] Nunit attribute, therefore it can be applied on the class level only. This attribute and its settings can be overridden by the **[Video]** attribute on a test method level (if necessary).

The **[WatchDog]** attribute has the only one mandatory ***Mode*** property which defines a video saving mode for all tests in a class. There are two possible values for this property: `AllTests` (video for all tests in a class will be recorded and saved) or `FailedTestsOnly` (recorded video will be saved for failed tests only). Here are the examples of the attribute usage:

```cs
[TestFixture, WatchDog(SaveInClass.AllTests)]
public class MyClass
{
    // your tests here
}
```
or
```cs
[WatchDog(SaveInClass.FailedTestsOnly)]
[TestFixture]
public class MyAnotherClass 
{
    // your tests here
}
```

See the [UsageAllClassLevelExamples](https://github.com/endless-qa/nunit-test-video-recorder/blob/master/NunitVideoRecorder/NunitVideoRecorderExamples/UsageAllClassLevelExamples.cs) file for more examples of the **[WatchDog]** attribute usage without overridden settings and [UsageFailedClassLevelExamples](https://github.com/endless-qa/nunit-test-video-recorder/blob/master/NunitVideoRecorder/NunitVideoRecorderExamples/UsageFailedClassLevelExamples.cs) file for the **[WatchDog]** attribute usage with overriding video recording settings for some specific tests with the [Video] attribute.