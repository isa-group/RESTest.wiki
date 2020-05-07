## Table of contents
1. [Test configuration files](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#test-configuration-files)
   1. [Generating a default test configuration file](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#generating-a-default-test-configuration-file)
      1. [Filters](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#filters)
1. [Parameter data generators](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#parameter-data-generators)
   1. [InputValue](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#inputvalue)
   1. [RandomInputValue](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#randominputvalue)
   1. [RandomEnglishWord](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#randomenglishword)
   1. [RandomNumber](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#randomnumber)
   1. [RandomDate](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#randomdate)
   1. RandomRegExp
   1. RandomBoolean
   1. RandomObject
   1. ObjectPerturbator
   1. RandomString
   1. BoundaryString
   1. RandomBoundaryString
   1. BoundaryNumber
   1. RandomBoundaryNumber
1. [Authorization](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#authorization)
## Test configuration files
RESTest requires a test configuration file which describes the authentication data - if applicable -, the paths and the operations to be tested, and the data generators to be used for each parameter of these operations. We support query, path, header, body and form - both ``application/x-www-form-urlencoded`` and ``multipart/form-data`` - parameters.

### Generating a default test configuration file
The class [DefaultTestConfigurationGenerator](https://github.com/isa-group/RESTest/blob/develop/src/main/java/es/us/isa/restest/configuration/generators/DefaultTestConfigurationGenerator.java) uses an OpenAPI specification to create a default test configuration file. Although it is a simple test configuration file, the generator is able to infer some data that saves work and time for the developer:
* The generator distinguishes the data type of a parameter: ``string``, ``number``, ``integer``, ``boolean``, ``enum``, ``array`` or ``file`` - the ``file`` type is only supported in OAS 2 -. It assigns the most suitable data generator for the parameter.
* The generator infers the regular expressions and the common constraints - such as ``min`` or ``max`` - of the parameters which are used by the data generators to produce accurate values.

#### Filters
You can filter the generation of the test configuration file by path and HTTP method:
* **Path.** The file produced will only contain the configuration for the operations of the path. For example, if you want to test the operations of ``user/playlists`` path, you must write the following code:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");     //This is the endpoint of the operation
````
If you want to test all paths, you must set the path to ``null``:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath(null);     //All paths
````
* **HTTP method.** You can filter by **GET** method:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");
playlistFilter.addGetMethod();
````
By **POST** method:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");
playlistFilter.addPostMethod();
````
By **PUT** method:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");
playlistFilter.addPutMethod();
````
By **DELETE** method:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");
playlistFilter.addDeleteMethod();
````
Or, if you don't want to filter by HTTP method at all, you can add all methods to the filter:
````java
TestConfigurationFilter playlistFilter = new TestConfigurationFilter();
playlistFilter.setPath("/user/playlists");
playlistFilter.addAllMethods();
````
## Test configuration parameters
This is the basic structure of a test configuration file:
````yaml
---
auth:

  # Authentication parameters

testConfiguration:
  testPaths:
  - testPath: /endpoint/path
    operations:
    - operationId: getSomething
      method: get
      testParameters:
      - name: parameter1
        weight: 0.5
        generator:

          # Generator parameters

      paramDependencies: null
      expectedResponse: 200
````
* **auth**: an object that contains the authorization data. The [authorization section](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#authorization) describes the description of the parameters.
* **testConfiguration**: this object contains the paths and the operations to be tested.
  * **testPaths**: a list of the paths to be tested.
  * **testPath**: the endpoint.
  * **operations**: a list of the path operations to be tested.
    * **operationId**: a unique ID which identifies the operation.
    * **method**: the HTTP method of the operation (GET, POST, PUT, DELETE).
    * **testParameters**: the list of the operation parameters.
      * **name**: the name of the parameter.
      * **weight**: it determines the frequency that this parameter is set in a request. A weight of 0 means it won't be used in any request, while a weight of 1 involves it will be used in every request.
      * **generator**: an object that contains the parameter generator data. The [Parameter data generators](https://github.com/isa-group/RESTest/wiki/Test-configuration-files#parameter-data-generators) section contains information of all the generators provided by RESTest.
    * **paramDependencies**: deprecated.
    * **expectedResponse**: deprecated.
## Parameter data generators
RESTest provides a set of generators which create parameter values for each API request. The test configuration file generator assigns a default generator for each parameter, but we strongly recommend to modify the setup of the generators and adapt it to meet your needs. These are the supplied generators:
### InputValue
This generator iterates a list of strings and provides them sequentially.
#### Parameters
* **values (required)**: the list of strings that will be iterated.
#### Example
````yaml
...

testParameters:
      - name: cityCode
        weight: 0.5
        generator:
          type: InputValue
          genParameters:
            - name: values
              values:
                - PAR
                - OPO
                - MAD
                - BER
                - NYC
                - MEL

...
````
### RandomInputValue
It iterates a list of strings and provides them in a random order. You can specify the strings as a list of values or you can provide the path to a CSV file where you store the possible values. This generator supports strings and files as values; you have to provide the paths to the files you want to include in the generator.
#### Parameters
You can only provide either **values** or **csv**. If you provide both parameters, the generator will only take into account the last one you supply.
* **values**: the list of strings - or the paths to the files - that will be iterated.
* **csv**: the path to the CSV file where you store the values to be iterated.
* **minValues**: In case the parameter accepts a list of values, you can specify a minimum of values to be included in the response. Defaults to 1.
* **maxValues**: In case the parameter accepts a list of values, you can specify a maximum of values to be included in the response. Defaults to 1.
* **separator**: In case the parameter accepts a list of values, you can specify the separator that delimits the values. Defaults to ','.
#### Example 1: list of strings
````yaml
...

testParameters:
      - name: cityCode
        weight: 0.5
        generator:
          type: RandomInputValue
          genParameters:
            - name: values
              values:
                - PAR
                - OPO
                - MAD
                - BER
                - NYC
                - MEL

...
````
#### Example 2: Parameter that accepts several values - CSV file
````yaml
...

testParameters:
      - name: cityCodes
        weight: 0.5
        generator:
          type: RandomInputValue
          genParameters:
            - name: csv
              values:
                - 'src/resources/city-codes.csv'
            - name: minValues
              values:
                - 2
            - name: maxValues
              values:
                - 4
            - name: separator
              values:
                - '-'
...
````
#### Example 3: list of files
````yaml
...

testParameters:
      - name: image
        weight: 0.5
        generator:
          type: RandomInputValue
          genParameters:
            - name: values
              values:
                - 'src/resources/image1.png'
                - 'src/resources/image2.jpg'
...
````
### RandomEnglishWord
It generates a random word - or sentence - in English.
#### Parameters
* **minWords**: The minimum number of words to be generated. Defaults to 1.
* **maxWords**: The maximum number of words to be generated. Defaults to 1.
#### Example
````yaml
...

testParameters:
      - name: sentence
        weight: 1
        generator:
          type: RandomEnglishWord
          genParameters:
            - name: minWords
              values:
                - 4
            - name: maxWords
              values:
                - 15
...
````
### RandomNumber
It generates a random number, which could be an integer or a floating-point number.
#### Parameters
* **type (required)**: the type of the number. Possible values are ``integer``, ``int32``, ``int64``, ``double``, ``number``, ``long`` or ``float``.
* **min**: the minimum value that can be generated. Defaults to the minimum possible value of the number type.
* **max**. the maximum value than can be generated. Defaults to the maximum possible value of the number type.
#### Example
````yaml
...

testParameters:
      - name: amount
        weight: 1
        generator:
          type: RandomNumber
          genParameters:
            - name: type
              values:
                - integer
            - name: min
              values:
                - 1
            - name: max
              values:
                - 20
...
````
### RandomDate
It generates a random date.
#### Parameters
You must not provide both **startDate** and **fromToday** parameters. If you provide both, the generator will only take into account the last one you supply.
* **startDate**: specifies the minimum date that can be generated. The date format must be ``yyyy-MM-dd``. Defaults to ten years ago from today.
* **endDate**: specifies the maximum date that can be generated. The date format must be ``yyyy-MM-dd``. Defaults to two years from today.
* **fromToday**: a boolean to specify the start date - that is, the minimum date to be generated - as today's date. Defaults to ``false``.
* **format**: the format of the dates to be generated. Defaults to ``yyyy-MM-dd HH:mm:ss``.
#### Example
````yaml
...

testParameters:
      - name: birthDate
        weight: 1
        generator:
          type: RandomDate
          genParameters:
            - name: fromToday
              values:
                - true
            - name: endDate
              values:
                - 2025-03-01
            - name: format
              values:
                - yyyy-MM-dd'T'HH:mm:ss'Z'
...
````
### RandomRegExp
It generates random values that match a regular expression.
#### Parameters
* **regExp (required)**: the regular expression that the generated values will match.
* **minLength**: specifies the minimum length of a generated string. Defaults to 1.
* **maxLength**: specifies the minimum length of a generated string. Defaults to 2<sup>31</sup> - 1.
#### Example
````yaml
...

testParameters:
      - name: latlng
        weight: 0.5
        generator:
          type: RandomRegExp
          genParameters:
            - name: regExp
              values:
                - ([-+])?([1-8]?\d(\.\d+)?|90(\.0+)?),\s*[-+]?(180(\.0+)?|((1[0-7]\d)|([1-9]?\d))(\.\d+)?)
...
````
### RandomBoolean
It generates random boolean values.
#### Parameters
* **trueProbability**: sets the probability to generate a ``true`` value. It must be between 0 and 1. Defaults to 0,5.
## Authorization
WIP