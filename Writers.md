## Table of contents

1. [The purpose of a Writer](#the-purpose-of-a-writer)
1. [IWriter](#iwriter)
1. [IWriter instances](#iwriter-instances)
   1. [RESTAssuredWriter](#restassuredwriter)


## The purpose of a Writer
A test writer transforms a set of abstract test cases into a set of concrete test cases, ready to be executed. RESTest currently supports the generation of JUnit test cases using the REST Assured framework, but other languages and frameworks could be supported.

## IWriter
You can create a new writer to use another framework for the execution of tests. You have to implement the [``IWriter``](https://github.com/isa-group/RESTest/blob/master/src/main/java/es/us/isa/restest/testcases/writers/IWriter.java) interface, which has only one method:

* ``void write(Collection<TestCase> testCases)``. From a collection of abstract test cases, the method converts them into executable code, for example, a Java class.

## IWriter instances
WIP

### RESTAssuredWriter
WIP