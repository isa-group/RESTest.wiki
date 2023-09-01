##  Introduction to the RESTest Mutation Package

The RESTest Mutation Package is a tool designed to enhance the quality of software testing in applications based on OpenAPI specifications. Its goal is to generate mutations in specifications and test cases, allowing for the assessment of the robustness of existing tests and the discovery of potential defects or vulnerabilities.

Mutation is an essential technique in black-box testing and plays a key role in evaluating the effectiveness of existing tests. With the RESTest Mutation Package, teams can explore broader scenarios, improve defect detection capabilities, and ensure the reliability and security of the final software.

The package includes various mutation operators that address different aspects of specifications and test cases. Its use helps teams continually improve test quality and, ultimately, develop more robust and reliable software.

In the following sections, detailed information will be provided on how to use the RESTest Mutation Package, its available mutation operators, practical examples, and guidelines for effective use. We hope this tool proves valuable to development and testing teams in their pursuit of more effective testing.


## Packages and Classes in the RESTest Mutation Package

This package contains the core classes related to mutation in the RESTest package. Here, you will find the main classes that enable mutations in OpenAPI specifications and test cases.

### TestCaseMutation

The TestCaseMutation class in RESTest is a critical component of the mutation testing technique. Its main purpose is to enable the controlled application of faults or mutations to valid test cases. These mutations are essential to assess the effectiveness of existing test cases and discover possible areas for improvement.

mutate Method:

The mutate method takes as input a valid test case and an OpenAPI-related operation (specifically an Operation object).

Its primary objective is to transform the valid test case into a defective or invalid test case by applying a series of predefined mutation operators. The available operators include:

INVALID_VALUE: Changes the value of a parameter in the valid test case to a value that does not comply with the parameter's constraints.

REMOVE_REQUIRED_PARAMETER: Removes a required parameter from the valid test case, turning it into an incomplete test case.

The method applies these operators in a random order to ensure an unbiased evaluation of test case quality.

If a mutation operator is successfully applied, the method returns a message indicating which operator was applied. If no mutation is applied, it returns an empty string.

Available Mutation Operators:

The mutate method is capable of applying different types of mutations to a valid test case, including:

Remove Required Parameter: This mutation involves removing a parameter that is necessary for the test case to be valid, making it a defective test case.

Change Parameter Value Type: This mutation consists of changing the data type of a parameter's value, such as using a string instead of an integer. This can lead the test case to an invalid state.

Violation of Parameter Constraints: This mutation involves introducing values that violate the specified constraints for a parameter, such as using an integer value greater than the maximum allowed value.

Note: It is essential to note that when applying a mutation, the original test case is modified. To preserve the original test case, it is recommended to clone it before calling this method.

### SchemaMutation

This class implements the logic for applying mutations to a specific schema in the OpenAPI specification.

### Package Pipelines: 

This package contains classes representing mutation pipelines or flows. The classes in this package define specific mutation flows that apply a combination of mutation rules.

#### DropSelectTypePipeline
Represents a mutation pipeline that applies the DropRule, SelectRule, and TypeRule to an OpenAPI specification schema.

### Package Rules

This package contains classes that implement individual mutation rules used in the RESTest Mutation Package.

#### DropRule
Implements a mutation rule that removes a random property from an object schema in the specification.

#### DuplicateRule
Implements a mutation rule that duplicates a random property from an object schema in the specification.

#### PathRule
An abstract class that provides the base structure for other mutation rules. It contains methods for applying mutations to schema paths.

#### SelectRule
Implements a mutation rule that selects a random property in an object schema and removes all other properties.

#### SingleRule
 An abstract class that extends PathRule and provides methods for applying mutations to a single node in a schema.

#### TypeRule
Implements a mutation rule that changes the data type of a schema, such as changing an integer to a string.

### Package Operators: 
This package contains classes that implement specific mutation operators to apply mutations to valid test cases.

#### InvalidParameterValue
Implements a mutation operator that changes the value of a parameter in a valid test case to an invalid value.

#### RemoveRequiredParameter
Implements a mutation operator that removes a required parameter from a valid test case, making it an invalid test case.

#### Package Invalidvalue
This package contains auxiliary classes used by the InvalidParameterValue operator to generate invalid values for parameters.


Each class and package plays a significant role in the RESTest mutation process, enabling mutations in OpenAPI specifications and test cases, thus enhancing the robustness and reliability of software tests based on OpenAPI.