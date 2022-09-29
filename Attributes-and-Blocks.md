The objective of the following discussion is to illustrate the relationship between
- attributes and blocks as defined within Terraform configuration (i.e., `.tf` files)
- schema defined within the provider
- gRPC message structure for transporting schema used in versions 5 and 6 of the plugin protocol 

The following examples all use the 
[attributes-blocks](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/) branch of this
repo which is built using the [terraform-plugin-framework](https://pkg.go.dev/github.com/hashicorp/terraform-plugin-framework).

## Overview / TL;DR

### Configuration

```terraform
resource "example_resource" "example" {     // block
  example_attribute = "value"               // attribute
  
  example_nested_block {                    // nested block
    example_attribute = "value"
    example_nested_nested_block {           // nested block
      example_attribute = "value"
    }
  }
  
  example_list_or_set_nested_attribute = [  // nested attribute - list or set (requires protocol version 6) 
    {
      example_attribute = "value"
    },
    {
      example_attribute = "value"
    }
  ]
  
  example_map_nested_attribute = {         // nested attribute - map (requires protocol version 6)
    "keyOne" = {
      example_attribute = "value"
    },
    "keyTwo" = {
      example_attribute = "value"
    }
  }
  
  example_single_nested_attribute = {     // nested attribute - object (requires protocol version 6)
    example_attribute = "value"
  }
}
```

### Schema

```go
tfsdk.Schema{
	Attributes: map[string]tfsdk.Attribute{
		"example_attribute": {
			Optional: true,
			Type:     types.StringType,
		},
		
        // nested attributes require protocol version 6
        "example_list_nested_attribute": {
            Optional: true,
            Attributes: tfsdk.ListNestedAttributes(map[string]tfsdk.Attribute{
                "example_attribute": {
                    Optional: true,
                    Type:     types.StringType,
                },
            }),
        },
		
        "example_map_nested_attribute": {
            Optional: true,
            Attributes: tfsdk.MapNestedAttributes(map[string]tfsdk.Attribute{
                "example_attribute": {
                    Optional: true,
                    Type:     types.StringType,
                },
            }),
        },
		
        "example_single_nested_attribute": {
            Optional: true,
            Attributes: tfsdk.SingleNestedAttributes(map[string]tfsdk.Attribute{
                "example_attribute": {
                    Optional: true,
                    Type:     types.StringType,
                },
            }),
        },
    },
    Blocks: map[string]tfsdk.Block{
		"example_nested_block": {
            NestingMode: tfsdk.BlockNestingModeList, 
            Attributes: map[string]tfsdk.Attribute{
				"example_attribute": {
                    Optional: true,
                    Type:     types.StringType,
                },
            },
            Blocks: map[string]tfsdk.Block{
                "example_nested_nested_block": {
                    NestingMode: tfsdk.BlockNestingModeList,
                    Attributes: map[string]tfsdk.Attribute{
                        "example_attribute": {
                            Optional: true,
                            Type:     types.StringType,
                        },
                    },
                },
            },
        },
    },
}
```

### Plugin Protocol

```protobuf
service Provider {
    rpc GetProviderSchema(GetProviderSchema.Request) returns (GetProviderSchema.Response);
}

message GetProviderSchema {
    message Request {
    }
    
    message Response {
        Schema provider = 1;
        map<string, Schema> resource_schemas = 2;
        map<string, Schema> data_source_schemas = 3;
        /* ... */
    }
}
```

### Version 5

```protobuf
message Schema {
  int64 version = 1;

  Block block = 2;
  
  message Block {
    repeated Attribute attributes = 2;
    repeated NestedBlock block_types = 3;
    /* ... */
  }

  message Attribute {
    bytes type = 2;
    /* ... */
  }

  message NestedBlock {
    Block block = 2;
    NestingMode nesting = 3;
    /* ... */
  }
}
```

### Version 6

```protobuf
message Schema {
  int64 version = 1;

  Block block = 2;
  
  message Block {
    repeated Attribute attributes = 2;
    repeated NestedBlock block_types = 3;
    /* ... */
  }

  message Attribute {
    bytes type = 2;
    Object nested_type = 10;
    /* ... */
  }

  message NestedBlock {
    Block block = 2;
    NestingMode nesting = 3;
    /* ... */
  }

  message Object {
    repeated Attribute attributes = 1;
    NestingMode nesting = 3;
    /* ... */
  }
}
```

## Terraform Configuration

[Terraform language](https://www.terraform.io/language) is used to define configuration and leverages 
[HCL](https://pkg.go.dev/github.com/hashicorp/hcl) (HashiCorp Configuration Language).

### Blocks in Configuration

A block is a container for all other content.

The top-level items within Terraform configuration files are all blocks.

In the [provider-resource-datasource.tf](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/examples/provider-resource-datasource.tf) 
configuration file, 
[terraform](https://www.terraform.io/language/settings#terraform-block-syntax), 
[provider](https://www.terraform.io/language/providers/configuration#provider-configuration-1), 
[resource](https://www.terraform.io/language/resources/syntax#resource-blocks) and 
[data](https://www.terraform.io/language/data-sources#using-data-sources) (data source) are all examples of blocks.

```terraform
terraform {
  /* ... */
}

provider "playground" {
  /* ... */
}

resource "playground_resource" "example" {
  /* ... */
}

data "playground_datasource" "example" {
  /* ... */
}
```

### Attributes in Configuration

Attributes assign values to names.

In the [resource.tf](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/examples/resources/resource.tf) 
configuration file, there are examples of primitive attributes and attributes that are collections.

```terraform
resource "playground_resource" "example" {
  bool_attribute = true

  float64_attribute = 1234.5

  int64_attribute = 9223372036854775807

  list_attribute = ["list-element", "list-element"]

  map_attribute = { "map-key-1" : "map-value-1" }

  /* ... */
}
```

### Nested Blocks in Configuration and State

Nested blocks are blocks that are contained within other blocks.

#### Configuration

In the [resource.tf](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/examples/resources/resource.tf)
configuration file, there are examples of nested blocks.

```terraform
resource "playground_resource" "example" {
  /* ... */
  list_nested_block {
    bool_attribute    = true
    float64_attribute = 1234.5
    int64_attribute   = 9223372036854775807
    list_attribute    = ["list-element", "list-element"]
    list_nested_nested_block {
      bool_attribute = true
    }
    list_nested_nested_block {
      bool_attribute = false
    }
  }
  list_nested_block {
    bool_attribute    = true
    float64_attribute = 1234.5
    int64_attribute   = 9223372036854775807
    list_attribute    = ["list-element", "list-element"]
    list_nested_nested_block {
      bool_attribute = true
    }
    list_nested_nested_block {
      bool_attribute = false
    }
  }
  /* ... */
}
```

The syntax for list and set nested blocks [can be confusing](https://github.com/hashicorp/terraform-plugin-docs/issues/47) 
as they **_do not_** appear as lists or sets within Terraform configuration files. As can be seen, multiple fields with the 
same name (e.g., list_nested_block) are used to specify a list or a set.

#### State

In contrast to the Terraform configuration file which has two entries for `list_nested_block`, the state file 
(`.tfstate`) contains a single key for `list_nested_block` and, its value is defined as an array of objects.

```json
{
  "version": 4,
  "terraform_version": "1.2.8",
  "serial": 1,
  "lineage": "599adb9c-4afb-9789-3242-6321992ab710",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "playground_resource",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/bendbennett/playground\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            ...
            "list_nested_block": [
              {
                "bool_attribute": true,
                "float64_attribute": 1234.5,
                "int64_attribute": 9223372036854775807,
                "list_attribute": [
                  "list-element",
                  "list-element"
                ],
                "list_nested_nested_block": [
                  {
                    "bool_attribute": true
                  },
                  {
                    "bool_attribute": false
                  }
                ]
              },
              {
                "bool_attribute": true,
                "float64_attribute": 1234.5,
                "int64_attribute": 9223372036854775807,
                "list_attribute": [
                  "list-element",
                  "list-element"
                ],
                "list_nested_nested_block": [
                  {
                    "bool_attribute": true
                  },
                  {
                    "bool_attribute": false
                  }
                ]
              }
            ]
            ...
          }
        }
      ]
    }
  ]
}
```

#### Some Limitations of Nested Blocks

- [Expressions](https://www.terraform.io/language/expressions) can usually only be used when assigning a value to an
  attribute.
    - [Dynamic Blocks](https://www.terraform.io/language/expressions/dynamic-blocks) provide a workaround for this
      limitation.
- Certain properties (e.g., [sensitive](https://www.terraform.io/plugin/framework/schemas#sensitive)) cannot be set
  directly on blocks.

### Nested Attributes in Configuration and State

Nested attributes are attributes that are contained within other attributes.

#### Configuration

In the [resource.tf](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/examples/resources/resource.tf)
configuration file, there are examples of nested attributes.

```terraform
resource "playground_resource" "example" {
  /* ... */
  list_nested_attribute = [
    {
      int64_attribute = 9223372036854775807
      list_attribute  = ["list-element", "list-element"]
    },
    {
      int64_attribute = 9223372036854775807
      list_attribute  = ["list-element", "list-element"]
    }
  ]
  /* ... */
}
```

#### State

Notice that in the state file (`.tfstate`) the representation of nested blocks and nested attributes is identical. 
There is a single key for `list_nested_attributes` and, its value is defined as an array of objects.

```json
{
  "version": 4,
  "terraform_version": "1.2.8",
  "serial": 1,
  "lineage": "599adb9c-4afb-9789-3242-6321992ab710",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "playground_resource",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/bendbennett/playground\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            ...
            "list_nested_attribute": [
              {
                "int64_attribute": 9223372036854775807,
                "list_attribute": [
                  "list-element",
                  "list-element"
                ]
              },
              {
                "int64_attribute": 9223372036854775807,
                "list_attribute": [
                  "list-element",
                  "list-element"
                ]
              }
            ]
            ...
          }
        }
      ]
    }
  ]
}
```            

## Provider Schema

[Schema](https://pkg.go.dev/github.com/hashicorp/terraform-plugin-framework/tfsdk#Schema) define the fields for a 
provider, resource or data source and the behaviour of those fields.

### Attributes in Schema

In the [example_resource.go](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/internal/provider/example_resource.go)
the schema corresponding to [primitive attributes and attributes that are collections](#attributes-in-configuration) defined in 
the Terraform configuration can be seen.

```go
tfsdk.Schema{
	Attributes: map[string]tfsdk.Attribute{
		/* ... */

		"bool_attribute": {
			Optional: true,
			Type:     types.BoolType,
		},

		"float64_attribute": {
			Optional: true,
			Type:     types.Float64Type,
		},

		"int64_attribute": {
			Optional: true,
			Type:     types.Int64Type,
		},

		"list_attribute": {
			Optional: true,
			Type:     types.ListType{ElemType: types.StringType},
		},

		"map_attribute": {
			Optional: true,
			Type:     types.MapType{ElemType: types.StringType},
		},
			
		/* ... */
	},
    Blocks: map[string]tfsdk.Block{
		/* ... */
    }
}
```

### Nested Blocks in Schema

In the [example_resource.go](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/internal/provider/example_resource.go)
the schema corresponding to [nested blocks](#nested-blocks-in-configuration-and-state) defined in the Terraform configuration can be seen.

```go
tfsdk.Schema{
    Attributes: map[string]tfsdk.Attribute{
        /* ... */
    },
	Blocks: map[string]tfsdk.Block{
		"list_nested_block": {
			NestingMode: tfsdk.BlockNestingModeList,
			Attributes: map[string]tfsdk.Attribute{
				"bool_attribute": {
					Optional: true,
					Type:     types.BoolType,
				},
				"float64_attribute": {
					Optional: true,
					Type:     types.Float64Type,
				},

				"int64_attribute": {
					Optional: true,
					Type:     types.Int64Type,
				},
				"list_attribute": {
					Optional: true,
					Type:     types.ListType{ElemType: types.StringType},
				},
			},
			Blocks: map[string]tfsdk.Block{
				"list_nested_nested_block": {
					NestingMode: tfsdk.BlockNestingModeList,
					Attributes: map[string]tfsdk.Attribute{
					    "bool_attribute": {
						    Optional: true,
						    Type:     types.BoolType,
					    },
					},
				},
			},
		},
		/* ... */
	}
}
```

### Nested Attributes

In the [example_resource.go](https://github.com/bendbennett/terraform-provider-playground/blob/attributes-blocks/internal/provider/example_resource.go)
the schema corresponding to [nested attributes](#nested-attributes-in-configuration-and-state) defined in the Terraform configuration can be seen.

```go
tfsdk.Schema{
    Attributes: map[string]tfsdk.Attribute{
        /* ... */
		"list_nested_attribute": {
			Optional: true,
			Attributes: tfsdk.ListNestedAttributes(map[string]tfsdk.Attribute{
				"int64_attribute": {
					Optional: true,
					Type:     types.Int64Type,
				},
				"list_attribute": {
					Optional: true,
					Type:     types.ListType{ElemType: types.StringType},
				},
			}),
		},
		/* ... */
	},
    Blocks: map[string]tfsdk.Block{
    /* ... */
    },
}
```


## Plugin Protocol

The plugin protocol defines a collection of RPCs and their associated messages.

Terraform issues a sequence of RPCs whenever any of the Terraform infrastructure commands (e.g., 
`terraform plan|apply|destroy`) are invoked. The first RPC issued in this sequence retrieves the schema from a provider.

The `GetSchema` or `GetProviderSchema` RPC is issued by Terraform depending upon whether version 5 or 6 of the protocol
is being used, respectively.

### GetSchema - Plugin Protocol Version 5

#### RPC

```protobuf
service Provider {
  rpc GetSchema(GetProviderSchema.Request) returns (GetProviderSchema.Response);
  /* ... */
}
```

#### GetProviderSchema Request and Response Messages

The response contains a `Schema` message for the provider and each of the resource(s) and data source(s).

The message structure for `Diagnostic` and `ServerCapabilities` have been omitted for brevity.

```protobuf
message GetProviderSchema {
    message Request {
    }
    
    message Response {
        Schema provider = 1;
        map<string, Schema> resource_schemas = 2;
        map<string, Schema> data_source_schemas = 3;
        repeated Diagnostic diagnostics = 4;
        Schema provider_meta = 5;
        ServerCapabilities server_capabilities = 6;
    }
}
```

The `Schema` has a top-level `Block`, which contains `Attribute`(s) and `NestedBlock`(s).

It can be seen that plugin protocol version 5 **_does not_** support nested attributes.

The `required`, `optional`, `computed` and `sensitive` fields can only be specified on `Attribute`.

```protobuf
message Schema {
    // The version of the schema.
    // Schemas are versioned, so that providers can upgrade a saved resource
    // state when the schema is changed.
    int64 version = 1;

    // Block is the top level configuration block for this schema.
    Block block = 2;
    
    message Block {
        int64 version = 1;
        repeated Attribute attributes = 2;
        repeated NestedBlock block_types = 3;
        string description = 4;
        StringKind description_kind = 5;
        bool deprecated = 6;
    }

    message Attribute {
        string name = 1;
        bytes type = 2;
        string description = 3;
        bool required = 4;
        bool optional = 5;
        bool computed = 6;
        bool sensitive = 7;
        StringKind description_kind = 8;
        bool deprecated = 9;
    }

    message NestedBlock {
        enum NestingMode {
            INVALID = 0;
            SINGLE = 1;
            LIST = 2;
            SET = 3;
            MAP = 4;
            GROUP = 5;
        }

        string type_name = 1;
        Block block = 2;
        NestingMode nesting = 3;
        int64 min_items = 4;
        int64 max_items = 5;
    }
}
```

#### Schema

The following is a JSON representation of the `GetProviderSchema.Response`.

Nested attributes are not present because they are not supported in plugin protocol version 5. 

```json
{
  "ServerCapabilities": {
    "PlanDestroy": true
  },
  "Provider": {
    "Version": 0,
    "Block": {
      "Version": 0,
      "Attributes": [
        ...
      ],
      "BlockTypes": [
        ...
      ],
      "Description": "",
      "DescriptionKind": 0,
      "Deprecated": false
    }
  },
  "ProviderMeta": null,
  "ResourceSchemas": {
    "playground_resource": {
      "Version": 0,
      "Block": {
        "Version": 0,
        "Attributes": [
          {
            "Name": "bool_attribute",
            "Type": "bool",
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "float64_attribute",
            "Type": "number",
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "int64_attribute",
            "Type": "number",
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "list_attribute",
            "Type": [
              "list",
              "string"
            ],
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "map_attribute",
            "Type": [
              "map",
              "string"
            ],
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          ...
        ],
        "BlockTypes": [
          {
            "TypeName": "list_nested_block",
            "Block": {
              "Version": 0,
              "Attributes": [
                {
                  "Name": "bool_attribute",
                  "Type": "bool",
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "float64_attribute",
                  "Type": "number",
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "int64_attribute",
                  "Type": "number",
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "list_attribute",
                  "Type": [
                    "list",
                    "string"
                  ],
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                }
              ],
              "BlockTypes": [
                {
                  "TypeName": "list_nested_nested_block",
                  "Block": {
                    "Version": 0,
                    "Attributes": [
                      {
                        "Name": "bool_attribute",
                        "Type": "bool",
                        "Description": "",
                        "Required": false,
                        "Optional": true,
                        "Computed": false,
                        "Sensitive": false,
                        "DescriptionKind": 0,
                        "Deprecated": false
                      }
                    ],
                    "BlockTypes": null,
                    "Description": "",
                    "DescriptionKind": 0,
                    "Deprecated": false
                  },
                  "Nesting": 2,
                  "MinItems": 0,
                  "MaxItems": 0
                }
              ],
              "Description": "",
              "DescriptionKind": 0,
              "Deprecated": false
            },
            "Nesting": 2,
            "MinItems": 0,
            "MaxItems": 0
          },
          ...
        ],
        "Description": "",
        "DescriptionKind": 0,
        "Deprecated": false
      }
    }
  },
  "DataSourceSchemas": {
    "playground_datasource": {
      "Version": 0,
      "Block": {
        "Version": 0,
        "Attributes": [
          ...
        ],
        "BlockTypes": [
          ...
        ],        
        "Description": "",
        "DescriptionKind": 0,
        "Deprecated": false
      }
    }
  },
  "Diagnostics": null
}
```

### GetProviderSchema - Plugin Protocol Version 6

#### RPC

```protobuf
service Provider {
  rpc GetProviderSchema(GetProviderSchema.Request) returns (GetProviderSchema.Response);
  /* ... */
}
```

#### GetProviderSchema Request and Response Messages

The response contains a `Schema` message for the provider and each of the resource(s) and data source(s).

The message structure for `Diagnostic` and `ServerCapabilities` have been omitted for brevity.

```protobuf
message GetProviderSchema {
    message Request {
    }
    
    message Response {
        Schema provider = 1;
        map<string, Schema> resource_schemas = 2;
        map<string, Schema> data_source_schemas = 3;
        repeated Diagnostic diagnostics = 4;
        Schema provider_meta = 5;
        ServerCapabilities server_capabilities = 6;
    }
}
```

The `Schema` has a top-level `Block`, which contains `Attribute`(s) and `NestedBlock`(s).

`Attribute`(s) in plugin protocol version 6 can contain nested attributes in the form of `Object`, which defines the 
nesting mode and the attributes it contains.

The `Schema` illustrates that `Block` can contain nested blocks, attributes and nested attributes. Whereas attributes
can only contain primitive attributes and nested attributes, they cannot contain blocks.

```protobuf
message Schema {
    // The version of the schema.
    // Schemas are versioned, so that providers can upgrade a saved resource
    // state when the schema is changed.
    int64 version = 1;

    // Block is the top level configuration block for this schema.
    Block block = 2;
    
    message Block {
        int64 version = 1;
        repeated Attribute attributes = 2;
        repeated NestedBlock block_types = 3;
        string description = 4;
        StringKind description_kind = 5;
        bool deprecated = 6;
    }

    message Attribute {
        string name = 1;
        bytes type = 2;
        Object nested_type = 10;
        string description = 3;
        bool required = 4;
        bool optional = 5;
        bool computed = 6;
        bool sensitive = 7;
        StringKind description_kind = 8;
        bool deprecated = 9;
    }

    message NestedBlock {
        enum NestingMode {
            INVALID = 0;
            SINGLE = 1;
            LIST = 2;
            SET = 3;
            MAP = 4;
            GROUP = 5;
        }

        string type_name = 1;
        Block block = 2;
        NestingMode nesting = 3;
        int64 min_items = 4;
        int64 max_items = 5;
    }

    message Object {
        enum NestingMode {
            INVALID = 0;
            SINGLE = 1;
            LIST = 2;
            SET = 3;
            MAP = 4;
        }

        repeated Attribute attributes = 1;
        NestingMode nesting = 3;

        // MinItems and MaxItems were never used in the protocol, and have no
        // effect on validation.
        int64 min_items = 4 [deprecated = true];
        int64 max_items = 5 [deprecated = true];
    }
}
```

#### Schema

The following is a JSON representation of the `GetProviderSchema.Response`.

Nested attributes (e.g., `list_nested_attributed`) are supported in plugin protocol version 5.

```json
{
  "ServerCapabilities": {
    "PlanDestroy": true
  },
  "Provider": {
    "Version": 0,
    "Block": {
      "Version": 0,
      "Attributes": [
        ...
      ],
      "BlockTypes": [
        ...
      ],
      "Description": "",
      "DescriptionKind": 0,
      "Deprecated": false
    }
  },
  "ProviderMeta": null,
  "ResourceSchemas": {
    "playground_resource": {
      "Version": 0,
      "Block": {
        "Version": 0,
        "Attributes": [
          {
            "Name": "bool_attribute",
            "Type": "bool",
            "NestedType": null,
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "float64_attribute",
            "Type": "number",
            "NestedType": null,
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "int64_attribute",
            "Type": "number",
            "NestedType": null,
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "list_attribute",
            "Type": [
              "list",
              "string"
            ],
            "NestedType": null,
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
          {
            "Name": "list_nested_attribute",
            "Type": null,
            "NestedType": {
              "Attributes": [
                {
                  "Name": "int64_attribute",
                  "Type": "number",
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "list_attribute",
                  "Type": [
                    "list",
                    "string"
                  ],
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                }
              ],
              "Nesting": 2
            },
            "Description": "",
            "Required": false,
            "Optional": true,
            "Computed": false,
            "Sensitive": false,
            "DescriptionKind": 0,
            "Deprecated": false
          },
            ...
        ],
        "BlockTypes": [
          {
            "TypeName": "list_nested_block",
            "Block": {
              "Version": 0,
              "Attributes": [
                {
                  "Name": "bool_attribute",
                  "Type": "bool",
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "float64_attribute",
                  "Type": "number",
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "int64_attribute",
                  "Type": "number",
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                },
                {
                  "Name": "list_attribute",
                  "Type": [
                    "list",
                    "string"
                  ],
                  "NestedType": null,
                  "Description": "",
                  "Required": false,
                  "Optional": true,
                  "Computed": false,
                  "Sensitive": false,
                  "DescriptionKind": 0,
                  "Deprecated": false
                }
              ],
              "BlockTypes": [
                {
                  "TypeName": "list_nested_nested_block",
                  "Block": {
                    "Version": 0,
                    "Attributes": [
                      {
                        "Name": "bool_attribute",
                        "Type": "bool",
                        "NestedType": null,
                        "Description": "",
                        "Required": false,
                        "Optional": true,
                        "Computed": false,
                        "Sensitive": false,
                        "DescriptionKind": 0,
                        "Deprecated": false
                      }
                    ],
                    "BlockTypes": null,
                    "Description": "",
                    "DescriptionKind": 0,
                    "Deprecated": false
                  },
                  "Nesting": 2,
                  "MinItems": 0,
                  "MaxItems": 0
                }
              ],
              "Description": "",
              "DescriptionKind": 0,
              "Deprecated": false
            },
            "Nesting": 2,
            "MinItems": 0,
            "MaxItems": 0
          },
            ...
        ],
        "Description": "",
        "DescriptionKind": 0,
        "Deprecated": false
      }
    }
  },
  "DataSourceSchemas": {
    "playground_datasource": {
      "Version": 0,
      "Block": {
        "Version": 0,
        "Attributes": [
          ...
        ],
        "BlockTypes": [
          ...
        ],
        "Description": "",
        "DescriptionKind": 0,
        "Deprecated": false
      }
    }
  },
  "Diagnostics": null
}
```

## Further Info

The following talks and documentation cover some aspects of Terraform and the HashiCorp Configuration Language (HCL), 
the plugin protocol and, the evolution of provider development in more detail.

- [A Tour of Terraform 0.12](https://www.hashicorp.com/resources/a-tour-of-terraform-0-12)
- [Plugin Protocol v6: What is a block, even?](https://www.youtube.com/watch?v=KBJbVyg4yRk)
- [The History of Terraform Providers](https://paddy.carvers.com/talks/hashiconf-digital-2020/)
- [Configuration Syntax](https://www.terraform.io/language/syntax/configuration#configuration-syntax)
- [Configuration Language](https://www.terraform.io/language)
