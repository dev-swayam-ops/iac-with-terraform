# Cheatsheet: Terraform Language (HCL)

## String Operations

| Operation | Syntax | Example |
|-----------|--------|---------|
| Interpolation | `"${var.name}"` | `"app-${var.env}-server"` |
| Concatenation | `concat(str1, str2)` | `concat("prefix-", var.name)` |
| Contains | `contains(list, value)` | `contains(["a","b"], "a")` |
| Split | `split(delimiter, string)` | `split(",", "a,b,c")` |
| Join | `join(delimiter, list)` | `join("-", ["app", "env"])` |
| Lookup | `lookup(map, key, default)` | `lookup(var.tags, "env", "unknown")` |

## Numeric Operations

| Operation | Syntax | Example |
|-----------|--------|---------|
| Addition | `a + b` | `var.count + 1` |
| Subtraction | `a - b` | `var.total - var.used` |
| Multiplication | `a * b` | `var.size * 1024` |
| Division | `a / b` | `var.total / var.count` |
| Modulo | `a % b` | `var.index % 2` |
| Range | `range(max)` or `range(min, max)` | `range(10)` or `range(1, 10)` |
| Min/Max | `min(a, b)` or `max(a, b)` | `max(var.size, 5)` |

## Data Types

| Type | Definition | Example |
|------|-----------|---------|
| String | Text | `"hello"` |
| Number | Integer/Float | `42` or `3.14` |
| Bool | True/False | `true` |
| List | Ordered collection | `["a", "b", "c"]` |
| Map | Key-value pairs | `{ key = "value" }` |
| Set | Unique collection | `toset(["a", "b"])` |
| Object | Typed map | `{ name = "string", count = number }` |
| Tuple | Fixed-length list | `[1, "a", true]` |

## Conditional Expressions

| Syntax | Purpose | Example |
|--------|---------|---------|
| `condition ? true_val : false_val` | Ternary operator | `var.prod ? "t3.large" : "t2.micro"` |
| `if condition { ... }` | Not valid in HCL! | Use ternary instead |

## For Expressions

| Type | Syntax | Example |
|------|--------|---------|
| List | `[for x in list : expr]` | `[for name in var.names : upper(name)]` |
| Map | `{for x in list : key => val}` | `{for env in var.envs : env => var.config[env]}` |
| Filter | `[for x in list : x if condition]` | `[for x in var.nums : x if x > 5]` |

## Loop Meta-Arguments

| Meta-Arg | Purpose | Access | Example |
|----------|---------|--------|---------|
| `count` | Loop counter | `count.index` | `count = var.num_instances` |
| `for_each` | Loop over map/set | `each.key`, `each.value` | `for_each = var.environments` |

## Resource Reference Syntax

| Syntax | Purpose | Example |
|--------|---------|---------|
| `resource_type.name.attribute` | Single resource | `aws_instance.web.id` |
| `resource[index].attribute` | With count | `aws_instance.web[0].id` |
| `resource[key].attribute` | With for_each | `aws_instance.web["prod"].id` |
| `resource[*].attribute` | Splat (all) | `aws_instance.web[*].id` |

## Variable Types and Validation

| Feature | Syntax | Example |
|---------|--------|---------|
| Variable definition | `variable "name" { type = string }` | See below |
| Type constraint | `type = string\|number\|bool\|list\|map\|object` | `type = list(string)` |
| Default value | `default = value` | `default = "dev"` |
| Validation rule | `validation { condition = ... }` | `condition = contains(["a","b"], var.x)` |
| Sensitive value | `sensitive = true` | Hides from output |

## Common Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `length(list\|map\|string)` | Get size | `length(var.names)` |
| `keys(map)` | Get map keys | `keys(var.config)` |
| `values(map)` | Get map values | `values(var.config)` |
| `merge(map1, map2)` | Combine maps | `merge(local.base, local.env)` |
| `concat(list1, list2)` | Combine lists | `concat([1], [2, 3])` |
| `distinct(list)` | Remove duplicates | `distinct(var.zones)` |
| `upper(string)` | Uppercase | `upper("hello")` |
| `lower(string)` | Lowercase | `lower("HELLO")` |
| `format(string, args)` | Format string | `format("%s-%d", var.app, var.env)` |
| `replace(string, old, new)` | Replace text | `replace(var.name, " ", "-")` |

## Local Values

| Syntax | Purpose |
|--------|---------|
| `locals { name = value }` | Define computed value |
| `local.name` | Reference computed value |

## Output Special Attributes

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `value` | Required - what to output | `value = aws_instance.web.id` |
| `description` | Document the output | `description = "Instance ID"` |
| `sensitive` | Hide from output | `sensitive = true` |
| `depends_on` | Explicit dependency | `depends_on = [aws_iam_role.example]` |

## Quick Syntax Examples

**List indexing:**
```hcl
var.names[0]           # First element
var.names[length(...)] # Last element
```

**Map access:**
```hcl
var.config["key"]      # String key
var.config.key         # Dot notation (key without special chars)
```

**String formatting:**
```hcl
"${var.name}-${var.env}"        # Interpolation
format("%s-%s", var.name, var.env)  # Format function
```

**Multiple conditionals:**
```hcl
var.prod ? var.size_prod : (var.staging ? var.size_staging : var.size_dev)
```
