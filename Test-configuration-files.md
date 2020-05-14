## Table of contents
1. [Test configuration files](#test-configuration-files)
   1. [Generating a default test configuration file](#generating-a-default-test-configuration-file)
      1. [Filters](#filters)
1. [Test configuration parameters](#test-configuration-parameters)
   1. [The 'weight' parameter](#the-weight-parameter)
1. [Parameter data generators](#parameter-data-generators)
   1. [InputValue](#inputvalue)
   1. [RandomInputValue](#randominputvalue)
   1. [RandomEnglishWord](#randomenglishword)
   1. [RandomNumber](#randomnumber)
   1. [RandomDate](#randomdate)
   1. [RandomRegExp](#randomregexp)
   1. [RandomBoolean](#randomboolean)
   1. [RandomObject](#randomobject)
   1. [ObjectPerturbator](#objectperturbator)
   1. [RandomString](#randomstring)
   1. [BoundaryString](#boundarystring)
   1. [RandomBoundaryString](#randomboundarystring)
   1. [BoundaryNumber](#boundarynumber)
   1. [RandomBoundaryNumber](#randomboundarynumber)
1. [Authorization](#authorization)
   1. [Example 1: Spotify authorization - OAuth Bearer](#example-1-spotify-authorization---oauth-bearer)
   1. [Example 2: YouTube authorization - API key](#example-2-youtube-authorization---api-key)
   1. [Example 3: Mailjet Email API authorization - Basic Authentication](#example-3-mailjet-email-api-authorization---basic-authentication)
   1. [Using JSON files to store your keys/tokens](#using-json-files-to-store-your-keystokens)
      1. [Using JSON files: Marvel authorization - API key](#using-json-files-marvel-authorization---api-key)
      1. [Using JSON files: GitHub authorization - OAuth Bearer](#using-json-files-github-authorization---oauth-bearer)
## Test configuration files
RESTest requires a test configuration file which describes the authentication data - if applicable -, the paths and the operations to be tested, and the data generators to be used for each parameter of these operations. We support query, path, header, body and form - both ``application/x-www-form-urlencoded`` and ``multipart/form-data`` - parameters.

### Generating a default test configuration file
The class [DefaultTestConfigurationGenerator](https://github.com/isa-group/RESTest/blob/develop/src/main/java/es/us/isa/restest/configuration/generators/DefaultTestConfigurationGenerator.java) uses an OpenAPI specification to create a default test configuration file. Although it is a simple test configuration file, the generator can infer some data that saves work and time for the developer:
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
* **auth**: an object that contains the authorization data. The [authorization section](#authorization) describes the description of the parameters.
* **testConfiguration**: this object contains the paths and the operations to be tested.
  * **testPaths**: a list of the paths to be tested.
  * **testPath**: the endpoint.
  * **operations**: a list of the path operations to be tested.
    * **operationId**: a unique ID which identifies the operation.
    * **method**: the HTTP method of the operation (GET, POST, PUT, DELETE).
    * **testParameters**: the list of the operation parameters.
      * **name**: the name of the parameter.
      * **[weight](#the-weight-parameter)**
      * **generator**: an object that contains the parameter generator data. The [Parameter data generators](#parameter-data-generators) section contains information of all the generators provided by RESTest.
    * **paramDependencies**: deprecated.
    * **expectedResponse**: deprecated.
### The 'weight' parameter
This parameter determines the frequency that this parameter is set in a request. A weight of 0 means it won't be used in any request, while a weight of 1 involves it will be used in every request. For example, the following test configuration:
````yaml
...

testConfiguration:
  testPaths:
  - testPath: /endpoint/path
    operations:
    - operationId: getSomething
      method: get
      testParameters:
      - name: parameter1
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
      - name: parameter2
        weight: 0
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
      paramDependencies: null
      expectedResponse: 200

...
````
determines that the parameter ``parameter1`` will be set in every request, while ``parameter2`` won't appear in any request.
## Parameter data generators
RESTest provides a set of generators which create parameter values for each API request. The test configuration file generator assigns a default generator for each parameter, but we strongly recommend to modify the setup of the generators and adapt it to meet your needs. These are the supplied generators:
### InputValue
This generator iterates a list of strings and provides those sequentially.
#### Required parameters
* **values**: the list of strings that will be iterated.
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

***

### RandomInputValue
It iterates a list of strings and provides those in a random order. You can specify the strings as a list of values or you can provide the path to a CSV file where you store the possible values. This generator supports strings and files as values; you have to provide the paths to the files you want to include in the generator.
#### Required parameters
You must only provide either **values** or **csv**. If you provide both parameters, the generator will only take into account the last one you supply.
* **values**: the list of strings - or the paths to the files - that will be iterated.
* **csv**: the path to the CSV file where you store the values to be iterated.
#### Optional parameters
* **minValues**: In case the parameter accepts a list of values, you can specify a minimum of values to be included in the response. Defaults to 1.
* **maxValues**: In case the parameter accepts a list of values, you can specify a maximum of values to be included in the response. Defaults to 1.
* **separator**: In case the parameter accepts a list of values, you can specify the separator that delimits the values. Defaults to ','.
#### Example 1 - List of strings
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
#### Example 2 - Parameter that accepts several values - CSV file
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
#### Example 3 - List of files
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

***

### RandomEnglishWord
It generates a random word - or sentence - in English.
#### Optional parameters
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

***

### RandomNumber
It generates a random number, which could be an integer or a floating-point number.
#### Required parameters
* **type**: the type of the number. Possible values are ``integer``, ``int32``, ``int64``, ``double``, ``number``, ``long`` or ``float``.
#### Optional parameters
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

***

### RandomDate
It generates a random date.
#### Optional parameters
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

***

### RandomRegExp
It generates random values that match a regular expression.
#### Required parameters
* **regExp**: the regular expression that the generated values will match.
#### Optional parameters
* **minLength**: specifies the minimum length of a generated string. Defaults to 1.
* **maxLength**: specifies the maximum length of a generated string. Defaults to 2<sup>31</sup> - 1.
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

***

### RandomBoolean
It generates random boolean values.
#### Optional parameters
* **trueProbability**: sets the probability to generate a ``true`` value. It must be between 0 and 1. Defaults to 0,5.
#### Example
````yaml
...

      testParameters:
      - name: onlyMyPlaylists
        weight: 0.5
        generator:
          type: RandomBoolean
          genParameters: []

...
````

***

### RandomObject
From a given list of JSON objects, this generator provides one of those randomly.
#### Required parameters
You must not provide both **values** and **files** parameters. If you provide both, the generator will only take into account the last one you supply.
* **values**: the list of JSON objects that will be iterated. You must specify the objects in the `objectValues` parameter in YAML format - [see the example](#example-1---list-of-values) -.
* **files**: a list of paths to the JSON files that will be iterated.
#### Example 1 - List of values
````yaml
...

      testParameters:
      - name: body
        weight: 0.5
        generator:
          type: RandomObject
          genParameters:
            - name: values
              values: null
              objectValues:
              - id: 1
                userName: user1
                text: I want more features!
                date: 2020-02-14T14:13:21.827+0000
                type: Request

...
````
#### Example 2 - List of file paths
````yaml
...

      testParameters:
      - name: body
        weight: 0.5
        generator:
          type: RandomObject
          genParameters:
            - name: files
              values:
              - 'src/resources/file1.json'
              - 'src/resources/file2.json'

...
````

***

### ObjectPerturbator
From a given JSON object, this generator transforms the given one into another JSON object. This new object may be invalid - it's not guaranteed -.
#### Required parameters
You must only provide either **object**, **stringObject** or **file**. If you provide more than one of these parameters together the generator will only take into account the last one you supply.
* **object**: the JSON object that will be perturbed. You must specify the object in the `objectValues` parameter in YAML format - [see the example](#example-1---object) -.
* **stringObject**: the JSON object that will be perturbed as a string.
* **file**: the path to the JSON file that will be perturbed.
#### Optional parameters
* **singleOrder**: a boolean that specifies if the generator must only apply single-order perturbations. A single-order perturbation implies, for example, that only one mutation is applied at a time. Defaults to ``true``.
#### Example 1 - Object
````yaml
...

      testParameters:
      - name: body
        weight: 0.5
        generator:
          type: ObjectPerturbator
          genParameters:
            - name: object
              values: null
              objectValues:
              - id: 1
                userName: user1
                text: I want more features!
                date: 2020-02-14T14:13:21.827+0000
                type: Request

...
````
#### Example 2 - String object
````yaml
...

      testParameters:
      - name: body
        weight: 0.5
        generator:
          type: ObjectPerturbator
          genParameters:
            - name: stringObject
              values:
              - '{"id":1,"userName":"user1","text":"I want more features!","date":"2020-02-14T14:13:21.827+0000","type":"Review"}'
...
````
#### Example 3 - JSON file path
````yaml
...

      testParameters:
      - name: body
        weight: 0.5
        generator:
          type: ObjectPerturbator
          genParameters:
            - name: file
              values:
              - 'src/resources/file1.json'

...
````

***

### RandomString
It generates random strings.
#### Optional parameters
* **minLength**: specifies the minimum length of a generated string. Defaults to 0.
* **maxLength**: specifies the maximum length of a generated string. Defaults to 10.
* **includeAlphabetic**: Defaults to ``true``. Set to ``false`` if you don't want to include alphabetic characters in the generated string. 
* **includeNumbers**: Defaults to ``false``. Set to ``true`` if you want to include numeric characters in the generated string.
* **includeSpecialCharacters**: Defaults to ``false``. Set to ``true`` if you want to include non-alphanumeric ASCII characters in the generated string.
#### Example
````yaml
...

      testParameters:
      - name: user_id
        weight: 0.5
        generator:
          type: RandomString
          genParameters:
          - name: minLength
            values:
            - 15
          - name: maxLength
            values:
            - 20
          - name: includeNumbers
            values:
            - true

...
````

***

### BoundaryString
This generator is used to test the range boundaries of a string parameter. It generates strings with ``minLength``, ``maxLength``, ``minLength + delta``, ``maxLength + delta``, ``minLength - delta`` - if it is a positive number - and ``maxLength - delta`` - if it is a positive number - lengths, and a string with a mean length - ``(minLength + maxLength) / 2`` -. These strings are stored in a list which is provided to an [InputValue](#inputvalue) generator.
#### Optional parameters
* **minLength**: it is the lower length boundary of the parameter. Defaults to 0.
* **maxLength**: it is the upper length boundary of the parameter. Defaults to 1024.
* **delta**: value added and substracted to ``minLength`` and ``maxLength``. Defaults to 2.
* **includeEmptyString**. Defaults to ``true``. Set to ``false`` if you don't want the empty string ``""`` to be a possible returned value.
* **includeNullCharacter**. Defaults to ``true``. Set to ``false`` if you don't want the null character ``"\0"`` to be a possible returned value.
#### Example
````yaml
...

      testParameters:
      - name: tweet
        weight: 0.5
        generator:
          type: BoundaryString
          genParameters:
          - name: minLength
            values:
            - 1
          - name: maxLength
            values:
            - 240
          - name: delta
            values:
            - 1
          - name: includeNullCharacter
            values:
            - false

...
````

***

### RandomBoundaryString
Same as [BoundaryString](#boundarystring), but it uses a [RandomInputValue](#randominputvalue) generator to iterate the generated strings.
#### Example
````yaml
...

      testParameters:
      - name: tweet
        weight: 0.5
        generator:
          type: RandomBoundaryString
          genParameters:
          - name: minLength
            values:
            - 1
          - name: maxLength
            values:
            - 240
          - name: delta
            values:
            - 1
          - name: includeEmptyString
            values:
            - false

...
````
***

### BoundaryNumber
This generator is used to test the range boundaries of a number parameter. It generates the following numbers: ``min``, ``max``, ``min + delta``, ``max + delta``, ``min - delta``, ``max - delta`` and ``(min + max) / 2``. These numbers are stored in a list which is provided to an [InputValue](#inputvalue) generator. It supports all number types.
#### Required parameters
* **type**: the type of the number. Possible values are ``integer``, ``int32``, ``int64``, ``double``, ``number``, ``long`` or ``float``.
#### Optional parameters
* **min**: it is the lower boundary of the parameter. Defaults to -2<sup>31</sup>.
* **max**: it is the upper boundary of the parameter. Defaults to 2<sup>31</sup>-1.
* **delta**: value added and substracted to ``min`` and ``max``. Defaults to 1.
#### Example
````yaml
...

      testParameters:
      - name: phoneNumber
        weight: 0.5
        generator:
          type: BoundaryNumber
          genParameters:
          - name: type
            values:
            - int32
          - name: min
            values:
            - 600000000
          - name: max
            values:
            - 749999999

...
````

***

### RandomBoundaryNumber
Same as [BoundaryNumber](#boundarynumber), but it uses a [RandomInputValue](#randominputvalue) generator to iterate the generated numbers.
#### Example
````yaml
...

      testParameters:
      - name: probability
        weight: 0.5
        generator:
          type: RandomBoundaryNumber
          genParameters:
          - name: type
            values:
            - double
          - name: min
            values:
            - 0.0
          - name: max
            values:
            - 1.0
          - name: delta
            values:
            - 0.1

...
````
## Authorization
You will usually want to test a secured API. RESTest supports any authentication scheme that only requires a request parameter, such as [API keys](https://swagger.io/docs/specification/authentication/api-keys/), [OAuth Bearer](https://swagger.io/docs/specification/authentication/bearer-authentication/) or [Basic Authentication](https://swagger.io/docs/specification/authentication/basic-authentication/). This is the structure of a test configuration file ``auth`` object:
````yaml
auth:
  required: true
  queryParams: []
  headerParams: []
  apiKeysPath: path/to/api/keys.json
  headersPath: path/to/header/parameters.json

...
````
Each API defines a different authorization process, so it is mandatory to read the API authorization documentation. Here we provide some examples with real APIs.
### Example 1: Spotify authorization - OAuth Bearer
The [Spotify API Authorization Guide](https://developer.spotify.com/documentation/general/guides/authorization-guide/) describes how to obtain a valid access token. You will use it to access the Spotify API. The token must be specified in the ``Authorization`` header parameter with the format ``Bearer: <YOUR_ACCESS_TOKEN>``. Then, you need to set a header parameter in the authorization configuration. You must add a ``name`` field, which is the name of the parameter - in this case, ``Authorization`` - and a ``value`` field where the OAuth Bearer is set:
````yaml
auth:
  required: true
  queryParams: []
  headerParams: 
    - name: Authorization
      value: Bearer <YOUR_ACCESS_TOKEN>
  apiKeysPath: null
  headersPath: null

...
````
### Example 2: YouTube authorization - API key
The [YouTube authorization guide](https://developers.google.com/youtube/registering_an_application) defines that the API supports both OAuth 2 and API keys. In this example, we will use an API key to authorize the requests. The API key must be provided in a query parameter called ``key``. Therefore, you must set a query parameter in the authorization configuration with the name ``key`` and the value ``<YOUR_API_KEY>``:
````yaml
auth:
  required: true
  queryParams: 
    - name: key
      value: <YOUR_API_KEY>
  headerParams: []
  apiKeysPath: null
  headersPath: null

...
````
### Example 3: Mailjet Email API authorization - Basic Authentication
The [Mailjet authorization guide](https://dev.mailjet.com/email/reference/overview/authentication/) describes that the requests use Basic Authentication to authorize them. The Basic Authentication requires to provide a username and a password, which in this case are the API key and the API secret key. It must be provided in the ``Authorization`` header parameter with the format ``Basic <TOKEN>``, where ``<TOKEN>`` is ``<username>:<password>`` - that is, ``<API key>:<API key secret>`` - encoded in Base64:
````yaml
auth:
  required: true
  queryParams: []
  headerParams: 
    - name: Authorization
      value: Basic <Base64 encoding of <username>:<password>>
  apiKeysPath: null
  headersPath: null

...
````
### Using JSON files to store your keys/tokens
RESTest is able to manage multiple API keys or token headers for a single API. You must use a JSON file with the following structure to use those tokens:
````json
{
     "AUTH_PARAMETER_NAME_1": [
         "AUTH_VALUE_1",
         "AUTH_VALUE_2",
         "AUTH_VALUE_3"
     ],
     "AUTH_PARAMETER_NAME_2": [
          "AUTH_VALUE_1",
          "AUTH_VALUE_2",
          "AUTH_VALUE_3"
    ],

"..."

    "AUTH_PARAMETER_NAME_N": [
          "AUTH_VALUE_1",
          "AUTH_VALUE_2",
          "AUTH_VALUE_3"
    ]
}
````
**The JSON file must be saved into** ``src/main/resources/auth/`` **folder, because it is the root path RESTest uses to open the files.** It supports auth configuration with a single token or with multiple tokens. **You have to specify the auth keys orderly**, because RESTest will select them in that way. In other words, if you have the following JSON:
````json
{
    "apikey_1": [
         "abc",
         "def"
    ],
    "apikey_2": [
         "ghi",
         "jkl"
    ]
}
````
RESTest will use ``apikey_1 = abc, apikey_2 = ghi`` or ``apikey_1 = def, apikey_2 = jkl`` as auth keys. **EVERY ARRAY OF AUTH KEYS MUST HAVE THE SAME SIZE.**
### Using JSON files: Marvel authorization - API key
The [Marvel authorization guide](https://developer.marvel.com/documentation/authorization) defines three query parameters to authorize a request: ``apikey``, which is the public key that Marvel provides you; ``ts``, which is a timestamp; and ``hash``, which is a md5 encoding of the result of concatenating ``ts``, your private key and your public key, in that order. For example, if you set ``ts`` to ``1``, your public key is ``abc`` and your private key is ``def``, you must set ``96cb4821d8d6ffdfcc488e147105c8fb`` as the ``hash`` parameter, which is the md5 encoding of ``1defabc``. This should be the structure of the file:
````json
{
    "ts": [
         "1"
    ],
    "apikey": [
         "<YOUR_API_KEY>"
    ],
    "hash": [
         "<MD5_HASH>"
    ]
}
````
We remember that the file must be stored in ``src/main/resources/auth/`` folder. This is the corresponding auth configuration if, for example, the filename is ``marvel_keys.json``:
````yaml
auth:
  required: true
  queryParams: []
  headerParams: []
  apiKeysPath: 'marvel_keys.json'
  headersPath: null

...
````
### Using JSON files: GitHub authorization - OAuth Bearer
The [GitHub authorization guide](https://developer.github.com/v3/#authentication) describes two ways to authorize the requests. We will use OAuth 2 for this example. The token must be specified in the ``Authorization`` header parameter with the format ``Bearer: <YOUR_ACCESS_TOKEN>``. This should be the structure of the JSON file:
````json
{
    "Authorization": [
         "Bearer <YOUR_ACCESS_TOKEN>"
    ]
}
````
We remember that the file must be stored in ``src/main/resources/auth/`` folder. This is the corresponding auth configuration if, for example, the filename is ``github_headers.json``:
````yaml
auth:
  required: true
  queryParams: []
  headerParams: []
  apiKeysPath: null
  headersPath: 'github_headers.json'

...
````