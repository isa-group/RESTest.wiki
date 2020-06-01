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
We have obtained the OAS specification of the Spotify API [from here](https://github.com/APIs-guru/openapi-directory/blob/master/APIs/spotify.com/v1/swagger.yaml) and we have generated a test configuration file with the operations GET of ``/v1/artists/{id}`` - [get an artist](https://developer.spotify.com/documentation/web-api/reference/artists/get-artist/) -, GET ``/v1/albums/{id}`` - [get an album](https://developer.spotify.com/documentation/web-api/reference/albums/get-album/) - and GET ``/v1/albums/{id}/tracks`` - [get an album's tracks](https://developer.spotify.com/documentation/web-api/reference/albums/get-albums-tracks/) -. We have those files in ``src/test/resources/Spotify`` directory. For the first test we will only use the required parameters of the properties file:
````properties
oaispecpath=src/test/resources/Spotify/swagger.yaml
confpath=src/test/resources/Spotify/testConf.yaml
````
RESTest will generate and execute 30 test cases, generating input and output coverage reports and statistics in a CSV file in each iteration until we stop the JVM.\
\
We want to change the configuration for the next test. In this case, we want to produce 20 test cases for each operation in each iteration, generating a maximum of 180 test cases. Therefore, the test will make 3 iterations - ``3 * 3 * 20 = 180`` -, and we want to add a delay of 30 seconds between iterations. We will put ``enablecsvstats`` to ``false`` as we don't want the CSV statistics file. We will set ``ignoredependencies`` to ``true`` as the operations we are testing don't have any inter parameter dependency. Besides, we don't want to produce faulty test cases, so we will set the ``faultyratio`` parameter to 0. We will also use ``targetdirjava``, ``packagename``, ``experimentname`` and ``testclassname`` as we want to make it clear that the test suite doesn't have any faulty test case:
````properties
oaispecpath=src/test/resources/Spotify/swagger.yaml
confpath=src/test/resources/Spotify/testConf.yaml

numtestcases=20
targetdirjava=src/generation/java/spotify_allNominal
packagename=spotify_allNominal
experimentname=SpotifyAllNominal
testclassname=SpotifyAllNominal
enablecsvstats=false
ignoredependencies=true
numtotaltestcases=180
delay=30
faultyratio=0
````