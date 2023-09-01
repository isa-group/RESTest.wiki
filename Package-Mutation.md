##  Introduction to the RESTest Mutation Package

The RESTest Mutation Package is a tool designed to enhance the quality of software testing in applications based on OpenAPI specifications. Its goal is to generate mutations in specifications and test cases, allowing for the assessment of the robustness of existing tests and the discovery of potential defects or vulnerabilities.

Mutation is an essential technique in black-box testing and plays a key role in evaluating the effectiveness of existing tests. With the RESTest Mutation Package, teams can explore broader scenarios, improve defect detection capabilities, and ensure the reliability and security of the final software.

The package includes various mutation operators that address different aspects of specifications and test cases. Its use helps teams continually improve test quality and, ultimately, develop more robust and reliable software.

In the following sections, detailed information will be provided on how to use the RESTest Mutation Package, its available mutation operators, practical examples, and guidelines for effective use. We hope this tool proves valuable to development and testing teams in their pursuit of more effective testing.


## Packages and Classes in the RESTest Mutation Package

This package contains the core classes related to mutation in the RESTest package. Here, you will find the main classes that enable mutations in OpenAPI specifications and test cases.

### SchemaMutation: 

This class implements the logic for applying mutations to a specific schema in the OpenAPI specification.

### TestCaseMutation: 

This class implements the logic for applying mutations to valid test cases and converting them into defective or invalid test cases.

### Package Pipelines: 

This package contains classes representing mutation pipelines or flows. The classes in this package define specific mutation flows that apply a combination of mutation rules.

    1. ### DropSelectTypePipeline: Represents a mutation pipeline that applies the DropRule, SelectRule, and TypeRule to an OpenAPI specification schema.

### Package Rules: 

This package contains classes that implement individual mutation rules used in the RESTest Mutation Package.

    1. ### DropRule: 
Implements a mutation rule that removes a random property from an object schema in the specification.

    1. ### DuplicateRule: 
Implements a mutation rule that duplicates a random property from an object schema in the specification.

    1. ### PathRule: 
An abstract class that provides the base structure for other mutation rules. It contains methods for applying mutations to schema paths.

    1. ### SelectRule: 
Implements a mutation rule that selects a random property in an object schema and removes all other properties.

    1. ### SingleRule:
 An abstract class that extends PathRule and provides methods for applying mutations to a single node in a schema.

    1. ### TypeRule: 
Implements a mutation rule that changes the data type of a schema, such as changing an integer to a string.

### Package Operators: 
This package contains classes that implement specific mutation operators to apply mutations to valid test cases.

    1. ### InvalidParameterValue: Implements a mutation operator that changes the value of a parameter in a valid test case to an invalid value.

    1. ### RemoveRequiredParameter: Implements a mutation operator that removes a required parameter from a valid test case, making it an invalid test case.

    1. ### Package Invalidvalue: This package contains auxiliary classes used by the InvalidParameterValue operator to generate invalid values for parameters.


Each class and package plays a significant role in the RESTest mutation process, enabling mutations in OpenAPI specifications and test cases, thus enhancing the robustness and reliability of software tests based on OpenAPI.