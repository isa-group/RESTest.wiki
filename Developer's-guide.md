## Table of contents
* [How to create new data generators](#how-to-create-new-data-generators)
* [How to create new test case generators](#how-to-create-new-test-case-generators)
* [How to create new writers](#how-to-create-new-writers)
* [New workflow steps](#new-workflow-steps)
* [Add new parameters to the properties file](#add-new-parameters-to-the-properties-file)
* [Write unit test cases for every new functionality](#write-unit-test-cases-for-every-new-functionality)
* [Document your code](#document-your-code)
* [Using SonarLint to avoid bugs, vulnerabilities and bad smells](#using-sonarlint-to-avoid-bugs-vulnerabilities-and-bad-smells)

## How to create new data generators

Every new data generator must be created implementing the [``ITestDataGenerator``]() interface. You have to implement - at least - two methods:

* ``Object nextValue()``. The method must generate a new value and return it.
* ``String nextValueAsString()``. Same as the previous one, but it returns the value as string.

You can use the generation strategy you prefer to implement your new generator. It must be put in a package inside ``es.us.isa.restest.inputs``. The default generators are classified by their generation strategy, so we recommend to also classify your generator.\
\
Once you have implemented your new generator, you must modify the [``TestDataGeneratorFactory``]() class to add support for the generator. You need to add a new case to the ``switch`` statement of the ``createTestDataGenerator`` method. This method returns a ``ITestDataGenerator``, so you have to create an instance of your generator inside the ``case`` statement. We recommend to create a new ``private static`` method with the name ``create<NameOfTheGeneratorClass>`` where you instantiate the generator with its parameters.  **Remember:** the ``String`` you add as a new case is the unique ``String`` that identifies your new generator in a test configuration file. 

## How to create new test case generators

The test cases can be generated with many strategies. At the moment, RESTest supports a [random strategy](https://github.com/isa-group/RESTest/wiki/Test-case-generators#the-random-test-case-generator) and a [constraint-based one](https://github.com/isa-group/RESTest/wiki/Test-case-generators#the-constraint-based-test-case-generator) - i.e. it is based on the inter parameter dependencies defined with [IDL](https://github.com/isa-group/RESTest/wiki/Inter-parameter-dependencies#idl-a-language-to-specify-inter-parameter-dependencies) -.\
\
You can implement a new test case generator extending the [``AbstractTestCaseGenerator``]() class. You have to implement - at least - the following methods:

* ``Collection<TestCase> generateOperationTestCases(Operation specOperation, es.us.isa.restest.configuration.pojos.Operation testOperation, String path, HttpMethod method)``. This method must generate a collection of test cases for a specific operation you want to test.
* ``TestCase generateNextTestCase(Operation specOperation, es.us.isa.restest.configuration.pojos.Operation testOperation, String path, HttpMethod method, String faultyReason)``. You will use this method in the previous one to generate each test case. The method must generate a test case for a specific operation.
* ``boolean hasNext()``. The method must return ``true`` if there are more test cases to be generated.

You will have to modify the ``createGenerator()`` method of the ``IterativeExample`` class to add support for your test case generator. You may have to [add new parameters to the properties file]() to fully support your new generator.

## How to create new writers

RESTest uses a writer class to instantiate the test cases using REST Assured. The writer generates a JUnit test class ready to be executed.

This tool allows you to create a new writer to use another framework for the execution of tests. You can even create a writer to generate white-box tests if you have access to the source code of an API. All you have to do is to implement the [``IWriter``]() interface, which has only one method:

* ``void write(Collection<TestCase> testCases)``. From a collection of domain-independent test cases, the method writes a Java class that instantiates those test cases in a framework.

Once you have implemented it, you can choose different strategies to add support to your writer. You can make RESTest to use its default writer and your writer, or you can replace the default one by your writer. Another strategy is to add new parameters to the properties file to select the writer to be used.

## New workflow steps
WIP
## Add new parameters to the properties file
WIP
## Write unit test cases for every new functionality
WIP
## Document your code
WIP
## Using SonarLint to avoid bugs, vulnerabilities and bad smells
WIP