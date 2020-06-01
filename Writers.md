RESTest uses a writer class to instantiate the test cases using REST Assured. The writer generates a JUnit test class ready to be executed.

You can create a new writer to use another framework for the execution of tests. You have to implement the [``IWriter``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/testcases/writers/IWriter.java) interface, which has only one method:

* ``void write(Collection<TestCase> testCases)``. From a collection of abstract test cases, the method converts them into executable code, for example, a Java class.