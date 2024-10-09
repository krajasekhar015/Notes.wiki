### PROVIDER CONFIGURATION
Providers allow Terraform to interact with cloud providers, SaaS providers, and other APIs. All Terraform configurations must declare which providers they require so that Terraform can install and use them. <br>
A provider configuration is created using a `provider` block:
```
provider "aws" {
    region  = "us-east-1"
}
```
### PROVIDER REQUIREMENTS
Each Terraform module must declare which providers it requires, so that Terraform can install and use them. Provider requirements are declared in a `required_providers` block. A provider requirement consists of a local name, a source location, and a version constraint: <br>
```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 1.0"
    }
  }
}
```
The `required_providers` block must be nested inside the top-level `terraform` block. <br>
Each argument in the `required_providers` block enables one provider. 
* The `key` determines the provider's local name (its unique identifier within this module), and the `value` is an object with the following elements:
* source - the global source address for the provider you intend to use, such as hashicorp/aws.

* version - a version constraint specifying which subset of available provider versions the module is compatible with.
---
### RESOURCE DEFINITION
Resources are the most important element in the Terraform language. Each resource block describes one or more infrastructure objects, such as virtual networks, compute instances, or higher-level components such as DNS records. <br>
What ever we create in cloud, it is referred as resources. <br>

<b>Resource Syntax<b/>

```
resource "resource_type" "resource_name" {
   argument_name        =  argument_value
}
```
Within the block body (between `{` and `}`) are the configuration arguments for the resource itself. The arguments often depend on the resource type. 

---
### ARGUMENTS
An argument assigns a value to a particular name:
```
instance_type = "t2.micro"
```
The identifier before the equals sign is the argument name, and the expression after the equals sign is the argument's value. Here, `instance_type` is special argument for `aws_instance` resource type.

---
### VARIABLES
Variable is a container that holds some value. <br>
**1. Defining Variables**
We define variables in the `variables.tf` file using `variable` block. <br>
*Variable Declaration*
```
variable "ami_id" {
  type           =  string
  default        =  "ami-09c813fb71547fc4f"
  description    =  "This is the AMI ID of devops-practice which is RHEL-9"
}
```
