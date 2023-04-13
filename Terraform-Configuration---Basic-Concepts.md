## Terraform general block syntex

In Terraform, a block is a fundamental syntax element used to define various components of your infrastructure as code. The general block syntax in Terraform is as follows:

```
BLOCK_TYPE "BLOCK_LABEL" "BLOCK_LABEL_VALUE" {

  # Block arguments and attributes
  ARGUMENT_NAME = ARGUMENT_VALUE
  ATTRIBUTE_NAME = ATTRIBUTE_VALUE
}
```

Here's a breakdown of the various parts of this syntax:

**BLOCK_TYPE**: This is the type of block being defined. Examples include resource, variable, output, data, and provider, among others.

**"BLOCK_LABEL"**: This is an optional label that can be used to identify the block. It is often used to reference the block elsewhere in your configuration.

**"BLOCK_LABEL_VALUE"**: This is the value associated with the block label, if one is provided.

**ARGUMENT_NAME**: This is the name of an argument that can be passed to the block. Arguments are used to configure the behavior of the block.

**ARGUMENT_VALUE**: This is the value associated with the argument. It can be a string, number, boolean, or other data type.

**ATTRIBUTE_NAME**: This is the name of an attribute associated with the block. Attributes are used to describe the current state of the block.

**ATTRIBUTE_VALUE**: This is the value associated with the attribute. It can be a string, number, boolean, or other data type.

Note that the specific syntax of a block will depend on the block type being used. For example, a resource block will have different arguments and attributes than a variable block. However, the general structure of a block is consistent across all block types in Terraform.
## Terraform Object types

In Terraform, there are several object types that are **used to represent various kinds of resources, variables, outputs, and other configurations**. Following are some examples of each:

### Resource:
 A resource is the most commonly used object type in Terraform. **It represents a piece of infrastructure that needs to be created, updated, or deleted**.

 #### AWS EC2
```
resource "aws_instance" "example" {
    ami           = "ami-0c55b159cbfafe1f0"
    instance_type = "t2.micro"
}
```
#### Azure 

```
resource "azurerm_resource_group" "example" {
    name     = "example"
    location = "West Europe"
    tags = {
        Name = "example-instance"
    }
}
```

### Variable: 
A variable is **used to pass data into a Terraform configuration**. It can be used to customize the behavior of a module or to provide input values for a resource. Below is an example of defining a variable:
```
variable "region" {
    type    = string
    default = "us-west-1"
}
```
### Output: 
An output is **used to expose data from a Terraform configuration**. It can be used to share information with other modules or to display values to the user. Here's an example of defining an output:
```
output "instance_public_ip" {
    value = aws_instance.example.public_ip
}
```
```
output "azurerm_resource_group" {
    value = azurerm_resource_group.example
}
```

### Data source: 
A data source is **used to retrieve information from an external system, such as AWS or Azure**. It can be used to reference an existing resource or to retrieve information that is needed to create a new resource. 

> Get AWS VPC id
```
data "aws_vpc" "example" {
  id = "vpc-12345678"
}
```
>  Get Resources from a Resource Group
```
data "azurerm_resources" "example" {
  resource_group_name = "example-resources"
}
```
### Provider: 
A provider is **used to configure and manage the lifecycle of an external service**, such as AWS or Azure. It is responsible for creating, updating, and deleting resources in that service.

```
provider "aws" {
  region = var.region
}
```

```
provider "azurerm" {
  features {
  }
}
```