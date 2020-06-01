## Table of contents
1. [Properties files: configuring RESTest execution](#properties-files-configuring-restest-execution)
1. [Parameters](#parameters)
1. [Example: Bikewise API](#example-bikewise-api)

## Properties files: configuring RESTest execution
RESTest needs a ``.properties`` file for setting up the experiment. We recommend to create a properties file for every API you test. This is the basic structure of a properties file:

```properties
# Required parameters
oaispecpath=path/to/oas/api/spec/file.yaml
confpath=path/to/test/conf/file.yaml

# Optional parameters
numtestcases=10
targetdirjava=folder/where/test/is/generated
packagename=packageNameOfTheTest
experimentname=nameOfTheAPI
testclassname=ClassNameOfTest
enableinputcoverage=true
enableoutputcoverage=true
enablecsvstats=true
ignoredependencies=false
numtotaltestcases=-1
delay=-1
faultyratio=0.1

#CBT only:
faultydependencyratio=0.1
reloadinputdataevery=100
inputdatamaxvalues=1000
```

## Parameters

These are the available parameters when configuring RESTest execution:

| **Parameter** | **Required** | **Type** | **Description** |
| --------- | ----------- | --------- | --------- |
| **oaispecpath** | Required | String | Path to the OpenAPI specification file.  |
| **confpath** | Required | String | Path to the test configuration file generated from the OpenAPI specification file.  |
| **numtestcases** | Optional | Integer | Number of test cases to generate **per operation**. For instance, if you test 4 operations and set this parameter to 5, 20 test cases will be generated in each iteration.  |
| **targetdirjava** | Optional | String | Directory where to store Java test classes.  |
| **packagename** | Optional | String | Package name of the generated test classes.  |
| **experimentname** | Optional | String | Identifier of the experiment performed. Used for folder names where test reports are generated (under `target` folder).  |
| **testclassname** | Optional | String | Name of the generated test classes.  |
| **enableinputcoverage** | Optional | Boolean | Set to `true` if you want to generate a report of the input coverage. Defaults to `true`. |
| **enableoutputcoverage** | Optional | Boolean | Set to `true` if you want to generate a report of the output coverage. Defaults to `true`.  |
| **enablecsvstats** | Optional | Boolean | Set to `true` if you want to generate statistics of the test cases, such as the parameters of every request or the number of nominal and faulty test cases. Defaults to `true`.  |
| **numtotaltestcases** | Optional | Integer | Total number of test cases to generate. Setting it to -1 will make RESTest to never stop.  |
| **delay** | Optional | Integer | Delay in milliseconds between iterations. Each iteration executed `numtestcases * number of operations tested` test cases. Set it to -1 to disable delay. Defaults to `-1`. |
| **faultyratio** | Optional | Float | Ratio (0-1) of faulty test cases to generate. A *faulty test case* is one that uses invalid request data and therefore expects a client error response from the API (4XX status code). Defaults to `0.1`.  |
| **ignoredependencies** | Optional | Boolean | Set to `false` to enable constraint-based testing (CBT). In CBT, [inter-parameter dependencies](https://github.com/isa-group/RESTest/wiki/Inter-parameter-dependencies) are handled when generating test cases. Defaults to `true`.  |
| **faultydependencyratio** | Optional for CBT | Float | Ratio (0-1) of faulty test cases to generate due to inter-parameter dependencies. These test cases violate one or more inter-parameter dependencies present in the operation and therefore are considered faulty. Defaults to `0.5`.  |
| **reloadinputdataevery** | Optional for CBT | Integer | Number of requests using the same randomly generated input data. Defaults to `100`.  |
| **inputdatamaxvalues** | Optional for CBT | Integer | Number of values used for each parameter when reloading input data. Defaults to `1000`.  |

## Example: Bikewise API

This is the RESTest configuration file for the Bikewise API:

```properties
numtestcases=10
oaispecpath=src/test/resources/Bikewise/swagger.yaml
confpath=src/test/resources/Bikewise/testConf.yaml
targetdirjava=src/generation/java/bikewise_example
packagename=bikewise_example
experimentname=bikewise_example
testclassname=BikewiseTest
enableinputcoverage=true
enableoutputcoverage=true
enablecsvstats=true
ignoredependencies=true
numtotaltestcases=80
delay=-1
faultyratio=0.1

# CBT only:
faultydependencyratio=0
reloadinputdataevery=10
inputdatamaxvalues=10
```

The Bikewise API has 4 operations, and we want to test all of them. With the configuration shown above, RESTest will generate 40 test cases in each iteration (`numtestcases=10` x 4 operations). There will be two iterations (`numtotaltestcases=80` ÷ 40 = 2 iterations) with no delay between them (`delay=-1`). Only random test cases will be generated, as CBT is disabled (`ignoredependencies=true`).

At the end of the execution, two test classes called `BikewiseTest_XXX` will have been generated under `src/generation/java/bikewise_example`. Furthermore, a set of test reports will have been generated at the following locations:
  - `target/test-data/bikewise_example`
  - `target/coverage-data/bikewise_example`
  - `target/allure-reports/bikewise_example`