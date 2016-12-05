We there are unit tests for data validation and some business logic function. Unit test code coverage isn't very big because the application is very frontend heavy so most functionality is tested in UI tests.

Automated UI tests use Teststack.White framework [[link](https://github.com/TestStack/White)], which basically is a wrapper for Microsofts's UIAutomation library.
[[link](https://msdn.microsoft.com/en-us/library/ms747327%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396)]

At the moment we have automated UI tests for 5 core use cases:

Adding client groups [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-client-groups-to-the-system)]

Adding clients [[use case](https://github.com/BA5S85/health-reporter/wiki/_Adding-new-clients-to-the-system)]

Adding test categories [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-categories)]

Adding tests [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-tests-to-the-system)]

Adding appraisals [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-appraisals-of-the-selected-client)]
