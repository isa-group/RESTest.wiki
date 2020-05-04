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
## Parameter data generators
WIP
## Custom parameter data generators
WIP
## Authentication
WIP