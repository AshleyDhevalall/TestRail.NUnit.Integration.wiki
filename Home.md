# **TestRail NUnit Integration**

The goal of this project is to provide automation capabilities to functional testing using [NUnit](https://nunit.org/) as the testing framework. This project enables you to add the results of tests executed in NUnit to [TestRail](https://www.gurock.com/testrail). **If you aren't using TestRail as your Test Case Management tool, this article will not be beneficial.**

### Prerequisites
* TestRail Server (On-premises) 
* Visual Studio 2017  
* NUnit Framework 2.6.x and above
* TestRail account to access the [TestRail API](http://docs.gurock.com/testrail-api2/start) for updating of test case results. 

### Assumptions
Each test class should map to a TestRail project and test suite.  

### Usage
* Update the TestRail server details in the app.config file.  
```
 <appSettings>
    <add key="testrailurl" value="testrail url" />
    <add key="username" value="username" />
    <add key="password" value="password" />
  </appSettings>
```


* Include a reference to the project.
* Inherit from the TestBase class in each of your test classes.
 
```
public class MyTests : TestBase
{
  ...
}
```

* In your test class include the TestRail project id [projectid] and the suite id [suiteid] as properties to the class.

```
[Property("suiteid", "your suite id here")]
[Property("projectid", "your project id here")]
public class MyTests : TestBase
{
  ...
}
```

* Include the TestRail case id [caseid] as a property to the test method. The steps contained in the test method should map to the test steps in the TestRail test case.

```
[Test, Property("caseid", "your case id here")]
public void GoogleTest()
{
  ..
}
```

* Execute the tests in your test class. 
* Open the project in TestRail and view the test runs. 
* A new test run will be created using the format (Test run - yyyy-MM-dd HH:mm)
* The results were updated by executing the NUnit tests.

## Authors

[Ashley Dhevalall](https://github.com/AshleyDhevalall)