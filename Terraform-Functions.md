## 1. Variable Validation List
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
## 2. Variable Size Validation
User has to pass two public subnet cidrs mandatorily. So, we write condition using validation funtion with length function.
```
variable "public_subnet_cidrs" {
  type = list(any)
  validation {
    condition     = length(var.public_subnet_cidrs) == 2
    error_message = "Please provide 2 valid public subnet CIDR"
  }
}
```

---
## 3. Select a Range of Elements from a List
`slice` function extracts some consecutive elements from within a list. <br>

**Syntax**
```
slice(list, startindex, endindex)
```
*startindex* is inclusive, while *endindex* is exclusive. This function returns an error if either index is outside the bounds of valid indices for the given list. <br>

**Example**
```
slice(data.aws_availability_zones.available.names, 0, 2)
```
Here, it will select first two availability zones.
 
---
## 4. Convert List to StringList 
`join` function converts list to stringlist 
```
value = join(",", my_list)
```

---
## 5. Convert Stringlist to List
`split` function converts stringlist to list
```
value = split(",", my_list)
```

---
