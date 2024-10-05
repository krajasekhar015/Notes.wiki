## 1. VARIABLE VALIDATION LIST
Input validation has been possible directly via the input variables. In order to restrict an input variable to a list of possible choices you can now do the following:
```
variable "instance_type" {
  default       = "t3.micro"
  type          = string
  description   = "Here user has been restricted to provide instance_type" 
  validation {
    condition     = contains(["t3.micro", "t3.medium", "t3.small"], var.instance_type)
    error_message = "instance_type can only be one of t3.micro, t3.medium, t3.small"
  }
}
```
Here, we have the variable `instance_type`. The valid options are: "t3.micro", "t3.medium", "t3.small". So in order to restrict the input I'm adding the validation block which contains the condition and the error message to display in case somebody tries to use an invalid value for the variable.

---





