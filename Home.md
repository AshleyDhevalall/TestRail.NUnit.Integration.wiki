**Introduction**

This project enables you to add the results of tests executed in NUnit to TestRail. If you are new to this topic, you should check out the [NUnit documentation](https://github.com/nunit/docs/wiki/NUnit-Documentation). The project makes use of the TestRail api to add results. 



App.config fields which need to be populated

Mandatory fields on tests

Explain how users can push the failed tests to the defect tracking system, if linked to TestRail

App.config fields which need to be populated
Mandatory fields on tests

Explain how users can push the failed tests to the defect tracking system, if linked to TestRail review the results  and select which test cases failures to push to the defect tracking system.

**Test Execution order**
<pre>

OneTimeSetUp from SetUpFixture (once per assembly)
     OneTimeSetUp from TestFixture (once per test class class)
          SetUp (before each test of the class)
               Test1
          TearDown (after each test of the class)
          SetUp
               Test2
          TearDown
...
     OneTimeTearDown from TestFixture (once per test class)
     OneTimeSetUp from TestFixture
...
     OneTimeTearDown from TestFixture
OneTimeTearDown from SetUpFixture (once per assembly)

</pre>