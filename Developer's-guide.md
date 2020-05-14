## Table of contents
* [How to create new data generators](#how-to-create-new-data-generators)
* [How to create new test case generators](#how-to-create-new-test-case-generators)
* [How to create new writers](#how-to-create-new-writers)
* [New workflow steps](#new-workflow-steps)
* [Add new parameters to the properties file](#add-new-parameters-to-the-properties-file)
* [Write unit test cases for every new functionality](#write-unit-test-cases-for-every-new-functionality)
* [Document your code responsibly](#document-your-code-responsibly)
* [Using SonarLint to avoid bugs, vulnerabilities and bad smells](#using-sonarlint-to-avoid-bugs-vulnerabilities-and-bad-smells)

## How to create new data generators

Every new data generator must be created implementing the [``ITestDataGenerator``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/inputs/ITestDataGenerator.java) interface. You have to implement - at least - two methods:

* ``Object nextValue()``. The method must generate a new value and return it.
* ``String nextValueAsString()``. Same as the previous one, but it returns the value as string.

You can use the generation strategy you prefer to implement your new generator. It must be put in a package inside ``es.us.isa.restest.inputs``. The default generators are classified by their generation strategy, so we recommend to also classify your generator.\
\
Once you have implemented your new generator, you must modify the [``TestDataGeneratorFactory``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/inputs/TestDataGeneratorFactory.java) class to add support for the generator. You need to add a new case to the ``switch`` statement of the ``createTestDataGenerator`` method. This method returns a ``ITestDataGenerator``, so you have to create an instance of your generator inside the ``case`` statement. We recommend to create a new ``private static`` method with the name ``create<NameOfTheGeneratorClass>`` where you instantiate the generator with its parameters.  **Remember:** the ``String`` you add as a new case is the unique ``String`` that identifies your new generator in a test configuration file. 

## How to create new test case generators

The test cases can be generated with many strategies. At the moment, RESTest supports a [random strategy](https://github.com/isa-group/RESTest/wiki/Test-case-generators#the-random-test-case-generator) and a [constraint-based one](https://github.com/isa-group/RESTest/wiki/Test-case-generators#the-constraint-based-test-case-generator) - i.e. it is based on the inter parameter dependencies defined with [IDL](https://github.com/isa-group/RESTest/wiki/Inter-parameter-dependencies#idl-a-language-to-specify-inter-parameter-dependencies) -.\
\
You can implement a new test case generator extending the [``AbstractTestCaseGenerator``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/generators/AbstractTestCaseGenerator.java) class. You have to implement - at least - the following methods:

* ``Collection<TestCase> generateOperationTestCases(Operation specOperation, es.us.isa.restest.configuration.pojos.Operation testOperation, String path, HttpMethod method)``. This method must generate a collection of test cases for a specific operation you want to test.
* ``TestCase generateNextTestCase(Operation specOperation, es.us.isa.restest.configuration.pojos.Operation testOperation, String path, HttpMethod method, String faultyReason)``. You will use this method in the previous one to generate each test case. The method must generate a test case for a specific operation.
* ``boolean hasNext()``. The method must return ``true`` if there are more test cases to be generated.

You will have to modify the ``createGenerator()`` method of the [``IterativeExample``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/main/IterativeExample.java) class to add support for your test case generator. You may have to [add new parameters to the properties file](#add-new-parameters-to-the-properties-file) to fully support your new generator.

## How to create new writers

RESTest uses a writer class to instantiate the test cases using REST Assured. The writer generates a JUnit test class ready to be executed.

This tool allows you to create a new writer to use another framework for the execution of tests. You can even create a writer to generate white-box tests if you have access to the source code of an API. All you have to do is to implement the [``IWriter``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/testcases/writers/IWriter.java) interface, which has only one method:

* ``void write(Collection<TestCase> testCases)``. From a collection of domain-independent test cases, the method writes a Java class that instantiates those test cases in a framework.

Once you have implemented it, you can choose different strategies to add support to your writer. You can make RESTest [to use its default writer and your writer](#new-workflow-steps), or you can replace the default one by your writer. Another strategy is to [add new parameters to the properties file](#add-new-parameters-to-the-properties-file) to select the writer to be used.

## New workflow steps

You may want or settle in the generation of another JUnit test class to use another testing strategy apart from the default one, or to compute and generate another statistics.

Every new workflow step you want to add must be included in the [``RESTestRunner``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/runners/RESTestRunner.java) class, which implements the workflow [described in this wiki](https://github.com/isa-group/RESTest/wiki/Description-of-the-workflow). You can create as much packages and Java files as needed to implement your new workflow step.

## Add new parameters to the properties file

RESTest provides a [set of configurable parameters](https://github.com/isa-group/RESTest/wiki/Properties-files) that allow to set the number of test cases to be generated, to ignore the inter parameter dependencies of an operation or to put the ratio of test cases that must be faulty. However, those parameter may not be enough to support a new writer, as there is no parameter to select between writers.

To add a new parameter, you must include a new `static` field that will be set in the ``setEvaluationParameters(String evalPropertiesFilePath)`` method of the [``IterativeExample``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/main/IterativeExample.java) class. You must use the ``readExperimentProperty(String evalPropertiesFilePath, String parameterName)`` to obtain the value of the parameter from the properties file. For example, here's how RESTest gets the value of the ``oaispecpath`` parameter:
````java
OAISpecPath = readExperimentProperty(evalPropertiesFilePath, "oaispecpath");
````

## Write unit test cases for every new functionality

It is vital to create unit tests for every new functionality you implement in a software project. A unit test proves if the functionality performs as it should be and helps to find bugs introduced due to change.

Those tests should be created and put into ``src/test/java`` folder. Every test class must have the same package name as the the Java class you are testing, and the same class name with the ``Test`` suffix.

## Document your code responsibly

Commenting your code is a helpful tool to clarify the purpose of the method/class you have implemented. But more helpful is to implement structured and readable code that does not need comments to be understood. The developer should make an effort to develop code where **inline** comments are not needed. 

Does that mean that you can't comment anything in your Java class? Not at all: there are classes and methods that needs a context to be understood, or there are special assumptions which needs to be clarified.

We recommend you to describe Java classes/interfaces including:

* A description of the class/interface that answers the following questions: _What this class does?_ and _How the code does it?_ just before the class declaration. You should use Javadoc:
````java
/**
    Description of your class
*/
public class DemoClass {}
```` 
* A description for methods that need a context to be understood. This description should answer the same questions as the description of a class. We recommend you to use Javadoc as well.
* A brief description of the class fields that need a context to be understood. The description should explain what the field is used for.

This is only a recommendation; you can comment your code as much as you want. Just remember: whatever the strategy you use to document it, your code **must be understandable**.

## Using SonarLint to avoid bugs, vulnerabilities and bad smells

RESTest uses [SonarCloud](https://sonarcloud.io/) to evaluate the quality and the security of the code. Every time we push a commit, [Travis CI](https://travis-ci.org/) triggers a new code analysis that detects bugs, vulnerabilities and [bad smells](https://docs.sonarqube.org/latest/user-guide/concepts). One of the cons of this tool is that it does not give you instant feedback: if you want to check the quality of your code, you have to push your changes or to trigger a manual analysis.

We recommend you to use [SonarLint](https://www.sonarlint.org/). It is an IDE extension which evaluates your code quality and security in real time, adding warnings in the flaws found. In summary:

> Fix issues before they exist

You can use it in [Eclipse](https://www.sonarlint.org/eclipse/), [IntelliJ IDEA](https://www.sonarlint.org/intellij/), [Visual Studio](https://www.sonarlint.org/visualstudio/) and [VS Code](https://www.sonarlint.org/vscode/). 