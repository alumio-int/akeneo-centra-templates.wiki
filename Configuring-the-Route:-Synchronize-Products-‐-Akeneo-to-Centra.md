# Description

In the Route "Synchronize Products - Akeneo to Centra", there is nothing to set up for the Route. Everything will be automatically converted from the Alumio Base Product schema to the Centra Product schema.

## List of Transformers

There is a long list of transformers used for the Incoming and outgoing parts. You can check the table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo to Centra - Products - Filter By Previous storage entities | Transformer to filter the previous stored entities Akeneo Products. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Centra - Product - Convert from Alumio Base Product - Base Mapping  | This Transformer to transform the structure of Alumio into the structure of Centra. |
| Transformers: Centra - Product - Convert from Alumio Base Product - Send to Centra  | Send the Products into Centra system |
