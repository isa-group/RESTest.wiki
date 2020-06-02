## Table of contents
1. [Add new parameters to the RESTest configuration file](#add-new-parameters-to-the-restest-configuration-file)
1. [Write unit test cases for every new functionality](#write-unit-test-cases-for-every-new-functionality)
1. [Document your code responsibly](#document-your-code-responsibly)
1. [Use SonarLint to avoid bugs, vulnerabilities and bad smells](#use-sonarlint-to-avoid-bugs-vulnerabilities-and-bad-smells)

## Add new parameters to the RESTest configuration file
Whenever you develop a new functionality that requires some parameter to be configured by the user, include that parameter in the [RESTest configuration file](https://github.com/isa-group/RESTest/wiki/RESTest-configuration-files).

To add a new parameter, you must include a new `static` field that will be set in the ``setEvaluationParameters(String evalPropertiesFilePath)`` method of the [``IterativeExample``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/main/IterativeExample.java) class. You must use the ``readExperimentProperty(String evalPropertiesFilePath, String parameterName)`` to obtain the value of the parameter from the properties file. For example, here's how RESTest gets the value of the ``oaispecpath`` parameter:
````java
OAISpecPath = readExperimentProperty(evalPropertiesFilePath, "oaispecpath");
````

## Write unit test cases for every new functionality

These tests should be placed under ``src/test/java`` folder. Every test class must have the same package name as the the Java class you are testing, and the same class name with the ``Test`` suffix.

## Document your code responsibly

  - Clarify the purpose of the methods/classes you implement.
  - Create structure and readable code that does not require many inline comments.
  - Use Javadoc for hard-to-understand or important methods/classes:

````java
/**
 * Description of your method.
 * 
 * @param demoParam Description of the parameter
 * @return What the method returns
 */
public String demoMethod(Integer demoParam) {...}
```` 

## Use SonarLint to avoid bugs, vulnerabilities and bad smells

RESTest uses [SonarCloud](https://sonarcloud.io/) to evaluate the quality and the security of the code. If you want to check the quality of your code before actually committing it, we recommend you to use [SonarLint](https://www.sonarlint.org/). It is an IDE extension which evaluates your code quality and security in real time, adding warnings in the flaws found. You can use it in [Eclipse](https://www.sonarlint.org/eclipse/), [IntelliJ IDEA](https://www.sonarlint.org/intellij/), [Visual Studio](https://www.sonarlint.org/visualstudio/) and [VS Code](https://www.sonarlint.org/vscode/).