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

    1. INVALID_VALUE: Changes the value of a parameter in the valid test case to a value that does not comply with the parameter's constraints.

    1. REMOVE_REQUIRED_PARAMETER: Removes a required parameter from the valid test case, turning it into an incomplete test case.

* The method applies these operators in a random order to ensure an unbiased evaluation of test case quality.

* If a mutation operator is successfully applied, the method returns a message indicating which operator was applied. If no mutation is applied, it returns an empty string.

#### Available Mutation Operators

The **mutate** method is capable of applying different types of mutations to a valid test case, including:

1. Remove Required Parameter: This mutation involves removing a parameter that is necessary for the test case to be valid, making it a defective test case.

1. Change Parameter Value Type: This mutation consists of changing the data type of a parameter's value, such as using a string instead of an integer. This can lead the test case to an invalid state.

1. Violation of Parameter Constraints: This mutation involves introducing values that violate the specified constraints for a parameter, such as using an integer value greater than the maximum allowed value.


### SchemaMutation

La clase SchemaMutation en RESTest es una parte fundamental de la suite de herramientas de mutación de RESTest. Su propósito principal es facilitar la aplicación controlada de mutaciones en especificaciones válidas OpenAPI, lo que permite evaluar la resistencia de las especificaciones y descubrir posibles defectos o vulnerabilidades.

#### Mutate Method

* El método mutate toma como entrada un esquema válido y una especificación OpenAPI relacionada (específicamente, un objeto OpenAPI).

* Su objetivo principal es transformar el esquema válido en un esquema defectuoso aplicando una serie de operadores de mutación predefinidos. Los operadores disponibles incluyen:

    1. DUPLICATE: Duplica una propiedad aleatoria en el esquema, lo que puede llevar a un esquema con propiedades redundantes.

    1. DROP_SELECT_TYPE: Aplica un flujo específico de mutación que incluye las reglas DropRule, SelectRule y TypeRule en el esquema de especificación OpenAPI.

* El método aplica estos operadores en un orden aleatorio para garantizar una evaluación imparcial de la calidad del esquema.

* Si se aplica con éxito un operador de mutación, el método devuelve un mensaje que indica cuál operador se aplicó. Si no se aplica ninguna mutación, devuelve una cadena vacía.

### Package Pipelines: 

Este paquete se encarga de gestionar los flujos de mutación o "pipelines". Las clases en este paquete definen y ejecutan secuencias específicas de mutación que involucran la aplicación de múltiples reglas de mutación.

#### DropSelectTypePipeline
El **DropSelectTypePipeline **es un componente destacado de este paquete. Actúa como un flujo de mutación diseñado para aplicar una combinación de reglas de mutación a un esquema de especificación OpenAPI. Estas reglas incluyen la 'DropRule', que elimina ciertas propiedades, la 'SelectRule', que retiene o elimina selectivamente propiedades, y la 'TypeRule', que modifica los tipos de datos dentro del esquema.

El **DropSelectTypePipeline **proporciona una herramienta poderosa para alterar sistemáticamente los esquemas de especificación OpenAPI, facilitando evaluaciones exhaustivas de su robustez y adaptabilidad en diversos escenarios.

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