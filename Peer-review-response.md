Our project was reviewed by the **Merchants registration and billing** team. We will refer to them as "the reviewing team" throughout the following document.

# Problems with running the app

We are aware of the problems with running our application that the reviewing team has pointed out in their review. Unfortunately, we, too, cannot determine what causes it. The reviewing team has proposed an observation that the failure seems to occur only on the machines running Windows 10. However, we have encountered the same problem on Windows 8.1, which suggests that this is not the case. The idea the reviewing team had that the problem might occur due to the machines missing some frameworks will be taken into consideration when investigating the case further.

# Inconsistencies between the requirements and the actual behaviour of the app

We have addressed all the issues mentioned by the reviewing team in their review. These are:

* Age for particular clients is not correctly calculated [[issue](https://github.com/health-reporter/health-reporter/issues/126)]
* Inconsistency between 11th requirement related to appraisals and the actual behaviour: the button for going back is denoted as "Back" instead of "Clients" [[issue](https://github.com/health-reporter/health-reporter/issues/127)]
* Update 2nd requirement related to tests: some fields are unnecessary and some are not described well enough [[issue](https://github.com/health-reporter/health-reporter/issues/128)]
* Update 8th requirement related to tests: choosing subcategory is not needed anymore [[issue](https://github.com/health-reporter/health-reporter/issues/129)]
* Program crashes after creating a new appraisal with a preset and then deleting a test that belongs under the preset [[issue](https://github.com/health-reporter/health-reporter/issues/130)]