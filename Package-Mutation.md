##  Introduction to the RESTest Mutation Package

The RESTest Mutation Package is a tool designed to enhance the quality of software testing in applications based on OpenAPI specifications. Its goal is to generate mutations in specifications and test cases, allowing for the assessment of the robustness of existing tests and the discovery of potential defects or vulnerabilities.

Mutation is an essential technique in black-box testing and plays a key role in evaluating the effectiveness of existing tests. With the RESTest Mutation Package, teams can explore broader scenarios, improve defect detection capabilities, and ensure the reliability and security of the final software.

The package includes various mutation operators that address different aspects of specifications and test cases. Its use helps teams continually improve test quality and, ultimately, develop more robust and reliable software.

In the following sections, detailed information will be provided on how to use the RESTest Mutation Package, its available mutation operators, practical examples, and guidelines for effective use. We hope this tool proves valuable to development and testing teams in their pursuit of more effective testing.


## Packages and Classes in the RESTest Mutation Package

This package contains the core classes related to mutation in the RESTest package. Here, you will find the main classes that enable mutations in OpenAPI specifications and test cases.

### TestCaseMutation

The **TestCaseMutation** class in RESTest is a critical component of the mutation testing technique. Its main purpose is to enable the controlled application of faults or mutations to valid test cases. These mutations are essential to assess the effectiveness of existing test cases and discover possible areas for improvement.

#### Mutate Method

* The mutate method takes as input a valid test case and an OpenAPI-related operation (specifically an Operation object).

* Its primary objective is to transform the valid test case into a defective or invalid test case by applying a series of predefined mutation operators. The available operators include:

    1. **INVALID_VALUE:** Changes the value of a parameter in the valid test case to a value that does not comply with the parameter's constraints.

    1. **REMOVE_REQUIRED_PARAMETER:** Removes a required parameter from the valid test case, turning it into an incomplete test case.

* The method applies these operators in a random order to ensure an unbiased evaluation of test case quality.

* If a mutation operator is successfully applied, the method returns a message indicating which operator was applied. If no mutation is applied, it returns an empty string.

#### Available Mutation Operators

The **mutate** method is capable of applying different types of mutations to a valid test case, including:

1. **Remove Required Parameter:** This mutation involves removing a parameter that is necessary for the test case to be valid, making it a defective test case.

1. **Change Parameter Value Type:** This mutation consists of changing the data type of a parameter's value, such as using a string instead of an integer. This can lead the test case to an invalid state.

1. **Violation of Parameter Constraints:** This mutation involves introducing values that violate the specified constraints for a parameter, such as using an integer value greater than the maximum allowed value.


### SchemaMutation

The SchemaMutation class in RESTest is a fundamental component of the RESTest mutation toolkit. Its primary purpose is to facilitate the controlled application of mutations to valid OpenAPI specifications, allowing for the assessment of specification robustness and the discovery of potential defects or vulnerabilities.

#### Mutate Method

* The mutate method takes as input a valid schema and a related OpenAPI specification (specifically, an OpenAPI object).

* Its main objective is to transform the valid schema into a faulty schema by applying a series of predefined mutation operators. The available operators include:

    1. **DUPLICATE:** Duplicates a random property in the schema, potentially leading to a schema with redundant properties.

    1. **DROP_SELECT_TYPE:** Applies a specific mutation flow that includes the DropRule, SelectRule, and TypeRule on the OpenAPI specification schema.

* The method applies these operators in a random order to ensure an unbiased assessment of schema quality.

* If a mutation operator is successfully applied, the method returns a message indicating which operator was applied. If no mutation is applied, it returns an empty string.

### Package Pipelines: 

This package is responsible for managing mutation flows or "pipelines." The classes in this package define and execute specific sequences of mutation that involve the application of multiple mutation rules.

#### DropSelectTypePipeline
The **DropSelectTypePipeline** is a prominent component of this package. It acts as a mutation flow designed to apply a combination of mutation rules to an OpenAPI specification schema. These rules include the 'DropRule,' which removes certain properties, the 'SelectRule,' which selectively retains or removes properties, and the 'TypeRule,' which modifies data types within the schema.

The **DropSelectTypePipeline** provides a powerful tool for systematically altering OpenAPI specification schemas, facilitating comprehensive assessments of their robustness and adaptability in various scenarios.

### Package Rules

Within this package, you will find classes dedicated to implementing individual mutation rules utilized within the RESTest Mutation Package.

### DropRule

**Overview**

The DropRule class is a fundamental component of the RESTest Mutation Package. Its purpose is to remove a randomly selected property from an object schema within an OpenAPI specification. This mutation rule contributes to the systematic mutation of specifications, enabling comprehensive evaluations of their robustness.

**Methods**

* **getInstance():** This method follows the Singleton pattern, ensuring a single instance of the DropRule class. It returns the existing instance or creates a new one if none exists.

* **applyNodeFuzzingRule(Schema<?> schema, String objectChild):** This method applies the mutation rule by removing a randomly selected property from the input schema. It ensures that at least one property remains in the schema after the operation.


### DuplicateRule

**Overview**

The DuplicateRule class is another key element of the RESTest Mutation Package. Its primary function is to duplicate a randomly selected property within an object schema in an OpenAPI specification. This mutation rule supports the generation of diverse specification scenarios for robustness evaluation.

**Methods**

* **getInstance():** This class follows the Singleton pattern to ensure a single instance.

* **applyNodeFuzzingRule(Schema<?> schema, OpenAPI spec):** This method implements the mutation rule by duplicating a randomly selected property from the input schema. It also generates a new schema for the duplicated property and adds it to the schema with a "-duplicated" suffix.

### PathRule

**Overview**

The PathRule class is a foundational element within the RESTest Mutation Package. It serves as an abstract class providing the basic structure for other mutation rules in the package. This class defines how mutation operations are applied to an OpenAPI schema. It handles scenarios involving both object and array data types within the schema.

**Methods**

* **apply(Schema<?> schema, OpenAPI spec):** This method applies mutation operations to the input schema based on its type (object or array). It also handles nested object schemas by recursively applying the mutation operations. The specific mutation logic for altering the schema is implemented in subclasses.

* **applyNodeFuzzingRule(Schema<?> schema, String objectChild):** This abstract method, which is implemented in subclasses, defines the core mutation operation for changing the schema.

### SelectRule

**Overview**

The SelectRule class is a versatile mutation rule in the RESTest Mutation Package. It selectively retains or removes properties from an object schema within an OpenAPI specification. This rule supports fine-grained mutation, allowing for focused testing of various specification aspects.

**Methods**

* **getInstance():** This class follows the Singleton pattern, ensuring a single instance.

* **applyNodeFuzzingRule(Schema<?> schema, String objectChild):** This method applies the mutation rule by selectively retaining a single property in the schema while removing all other properties. It ensures that at least one property remains in the schema after the operation.

### SingleRule

**Overview**

The SingleRule class is an abstract class within the RESTest Mutation Package. It serves as a base class for mutation rules that focus on altering individual properties or aspects of an OpenAPI schema. Subclasses of this rule implement specific mutation operations for different aspects of the schema.

**Methods**

* **apply(Schema<?> schema, boolean internalNode, OpenAPI spec):** This method applies mutation operations to the input schema, considering whether it is an internal node or not. If the schema is of type "array," it applies the operation to its items. If the schema contains properties, it processes them based on whether they are nested or not. Subclasses implement the core mutation logic for altering the schema.

### TypeRule

**Overview**

The TypeRule class is a comprehensive mutation rule within the RESTest Mutation Package. Its primary function is to change the data type of a schema. This rule allows for the alteration of data types such as converting a string property into an integer property or vice versa.

**Methods**

* **getInstance():** This class follows the Singleton pattern, ensuring a single instance.

* **applyNodeFuzzingRule(Schema<?> schema, OpenAPI spec):** This method implements the mutation rule by changing the data type of the input schema to a randomly selected data type, ensuring diversity in the generated specifications. It also clears the example value, promoting consistency in testing.

### Package Operators: 
This package contains classes that implement specific mutation operators to apply mutations to valid test cases.

#### InvalidParameterValue
Implements a mutation operator that changes the value of a parameter in a valid test case to an invalid value.

#### RemoveRequiredParameter
Implements a mutation operator that removes a required parameter from a valid test case, making it an invalid test case.

#### Package Invalidvalue
This package contains auxiliary classes used by the InvalidParameterValue operator to generate invalid values for parameters.


Each class and package plays a significant role in the RESTest mutation process, enabling mutations in OpenAPI specifications and test cases, thus enhancing the robustness and reliability of software tests based on OpenAPI.