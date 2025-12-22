Leia is a is a governance and metadata framework aimed at providing for managing definitions of data structures, known as **schemas**.
It provides tools to define and store these *schema blueprints*, retrieve them,
validate whether data conforms to the defined structure and rules, and process
messages, including transforming them from one schema format to another before
delivering them to various backends.

Capabilities include

* A versioned schema registry, to register various schemas with all primitive and custom data-types, bound by a maker-checker process, with customizable RBAC.
* Ability to dynamically create classifications, PII, TIME_SENSITIVE etc
* A RESTful interface and a console to manage the said schemas, to allow for easier integrations
* A client to help serialize and de-serialize the data, at production and consumption levels respectively, with a fluid interface that can work with any infrastructure component.
* Supports multiple types, json, avro and protobuf
* Supports event multiplexing, multiplexing one event into different events


## Visual Overview

```mermaid
flowchart TD
    A0["SchemaKey & SchemaDetails
"]
    A1["SchemaAttribute
"]
    A2["SchemaRepository
"]
    A3["SchemaRetriever
"]
    A4["SchemaIngestor
"]
    A5["LeiaSchemaValidator
"]
    A6["SchemaBuilder
"]
    A7["LeiaMessageProduceClient
"]
    A8["TransformationTarget
"]
    A9["MessageProcessor
"]
    A2 -- "Stores/Retrieves" --> A0
    A3 -- "Uses" --> A2
    A4 -- "Manages via" --> A2
    A0 -- "Contains" --> A1
    A6 -- "Creates definition" --> A0
    A6 -- "Creates" --> A1
    A5 -- "Validates against" --> A0
    A5 -- "Validates" --> A1
    A0 -- "Contains" --> A8
    A8 -- "References key" --> A0
    A7 -- "Uses validator" --> A5
    A7 -- "Applies transformation" --> A8
    A7 -- "Sends to" --> A9
```

## Chapters

1. [SchemaKey & SchemaDetails
](01_schemakey___schemadetails_.md)
2. [SchemaAttribute
](02_schemaattribute_.md)
3. [SchemaBuilder
](03_schemabuilder_.md)
4. [SchemaRepository
](04_schemarepository_.md)
5. [SchemaRetriever
](05_schemaretriever_.md)
6. [SchemaIngestor
](06_schemaingestor_.md)
7. [LeiaSchemaValidator
](07_leiaschemavalidator_.md)
8. [TransformationTarget
](08_transformationtarget_.md)
9. [LeiaMessageProduceClient
](09_leiamessageproduceclient_.md)
10. [MessageProcessor
](10_messageprocessor_.md)

---