---
title: 'Convert a list of maps into a single map using Terraform'
date: 2027-01-02
tags: [terraform]
---
To convert a list of maps into a single map, use the `...` operator to
pass each item of a list as an argument to the `merge` function i.e.
`merge(<list-of-maps>...)`

## Example

Given the following data:

```hcl
locals {
  records = [
    {
      "example.com__A" = {
        "name"    = ""
        "records" = ["127.0.0.1"]
        "type"    = "A"
      },
      "sub.example.com__A" = {
        "name"    = "sub"
        "records" = ["10.0.0.16"]
        "type"    = "A"
      }
    },
    {
      "example.org__A" = {
        "name"    = ""
        "records" = ["127.0.0.1"]
        "type"    = "A"
      },
      "sub.example.org__A" = {
        "name"    = "sub"
        "records" = ["10.0.0.8"]
        "type"    = "A"
      }
    }
  ]
}
```

Convert this into a single map using `merge(<list-of-maps>...)`:

```hcl
locals {
  flattened_records = merge(local.records...)
}
```

The resulting data is a single map, which looks like the following:

```hcl
{
  "example.com__A" = {
    "name" = ""
    "records" = [
      "127.0.0.1",
    ]
    "type" = "A"
  }
  "example.org__A" = {
    "name" = ""
    "records" = [
      "10.0.0.16",
    ]
    "type" = "A"
  }
  "sub.example.com__A" = {
    "name" = "sub"
    "records" = [
      "127.0.0.1",
    ]
    "type" = "A"
  }
  "sub.example.org__A" = {
    "name" = "sub"
    "records" = [
      "10.0.0.8",
    ]
    "type" = "A"
  }
}
```

Related:
* <https://developer.hashicorp.com/terraform/language/expressions/function-calls#expanding-function-arguments>
