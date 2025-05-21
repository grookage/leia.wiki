Welcome to the first chapter of the Leia tutorial! Leia is designed to help you manage the definitions of your data structures, often called "schemas." Before we dive into how Leia works, let's understand the two most fundamental concepts: `SchemaKey` and `SchemaDetails`.

Imagine you have a huge library filled with blueprints for different kinds of things – maybe blueprints for a house, a car, or even a specific type of toy. How do you organize this library so you can quickly find the exact blueprint you need? And once you find it, how do you know all the important details about that blueprint?

This is where `SchemaKey` and `SchemaDetails` come in!

## What Problem Are We Solving?

In the world of software, data comes in many shapes and sizes. A "User" might have a name, email, and age, while an "Order" might have items, a price, and a shipping address. These are different data structures, each with its own set of rules and fields.

As your applications grow, you'll have many different types of data structures. You need a way to:

1.  **Uniquely identify** each specific version of each data structure definition.
2.  Store **all the information** about that definition (what fields it has, what rules apply, etc.).

`SchemaKey` is the answer to the first point, and `SchemaDetails` is the answer to the second.

## Concept 1: SchemaKey - The Unique ID Card

Think of `SchemaKey` as the unique ID card or passport for a specific schema definition. Just like your passport uniquely identifies *you*, a `SchemaKey` uniquely identifies *one specific version* of *one specific schema*.

Why does it need to be complex? Data schemas often need to be managed within different organizational contexts. For example, a "User" schema might be defined differently by different departments or for different customers.

A `SchemaKey` combines several pieces of information to create this unique identifier:

*   `orgId`: Identifies the organization.
*   `tenantId`: Identifies the specific tenant or customer within the organization.
*   `namespace`: Groups schemas logically (e.g., "customer_data", "product_catalog").
*   `schemaName`: The name of the schema (e.g., "User", "Order").
*   `version`: The specific version of that schema (e.g., "v1", "v2").
*   `type`: (Optional, often used for schema format, e.g., "JSONSchema").

By combining these, Leia can pinpoint exactly which schema definition you're referring to. For instance, `org=AcmeCorp, tenant=customerA, namespace=profiles, name=User, version=v1` refers to one very specific blueprint.

Let's look at the code for `SchemaKey`:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/schema/SchemaKey.java
package com.grookage.leia.models.schema;

import lombok.AllArgsConstructor; // Helps create constructors
import lombok.Builder; // Helps build objects easily
import lombok.Data; // Adds getters, setters, etc.
import lombok.NoArgsConstructor; // Helps create empty constructors

import javax.validation.constraints.NotBlank; // Ensures fields are not just whitespace

@Builder // Allows building with SchemaKey.builder()...build()
@AllArgsConstructor
@Data // Provides essential methods (getters, setters, equals, hashCode)
@NoArgsConstructor
public class SchemaKey {
    @NotBlank
    private String orgId;
    @NotBlank
    private String namespace;
    @NotBlank
    private String tenantId;
    @NotBlank
    private String schemaName;
    @NotBlank
    private String version;
    @NotBlank
    private String type;

    // ... other methods like getReferenceId(), hashCode(), equals()
}
```

This simple class holds all the components needed for the unique ID. The `getReferenceId()` method (not shown completely above but present in the source) combines these parts into a single unique string that Leia uses internally, like a unique serial number for the ID card.

```java
// File: leia-models/src/main/java/com/grookage/leia/models/schema/SchemaKey.java
// ... other imports and annotations
public class SchemaKey {
    // ... fields

    @JsonIgnore // Tells Jackson to ignore this field during JSON serialization
    public String getReferenceId() {
        // Combines the key parts with a delimiter (e.g., "_") and makes it uppercase
        return Joiner.on(SchemaConstants.KEY_DELIMITER).join(orgId,
                namespace,
                tenantId,
                schemaName,
                version
        ).toUpperCase(Locale.ROOT);
    }

    // ... hashCode() and equals() methods rely on getReferenceId()
}
```

The `getReferenceId()` is crucial because it provides a consistent way to uniquely represent the key, which is used internally by Leia for storage and lookups.

## Concept 2: SchemaDetails - The Full Blueprint

Once you have the ID card (`SchemaKey`), you need the actual blueprint itself. `SchemaDetails` holds all the information about a specific schema definition identified by its `SchemaKey`. It's like the full contents of the book in our library analogy, or the detailed drawings and specifications in a blueprint.

What does `SchemaDetails` contain?

*   The **`SchemaKey`**: Yes, the blueprint *includes* its own ID card!
*   `description`: A human-readable explanation of the schema.
*   `schemaState`: The current state of the schema (e.g., DRAFT, ACTIVE, DEPRECATED).
*   `schemaType`: The format of the schema (e.g., JSON_SCHEMA).
*   `validationType`: How data conforming to this schema should be validated.
*   `attributes`: The definition of each field (like 'name', 'email', 'age') within the schema. We'll explore this in detail in the next chapter!
*   `transformationTargets`: Information about how data conforming to this schema can be transformed.
*   `histories`: A log of changes made to this schema definition over time.
*   `tags`: Labels for grouping or categorizing schemas.

Essentially, `SchemaDetails` is the complete package of information Leia needs to understand and manage a specific data structure definition.

Here's a look at the code for `SchemaDetails`:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/schema/SchemaDetails.java
package com.grookage.leia.models.schema;

import com.grookage.leia.models.attributes.SchemaAttribute; // Definition of fields
import com.grookage.leia.models.schema.engine.SchemaState; // State like ACTIVE, DRAFT
// ... other imports for history, transformation targets, etc.
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import javax.validation.constraints.NotNull; // Ensures fields are not null
import javax.validation.Valid; // Validates nested objects like SchemaKey
import javax.validation.constraints.NotEmpty; // Ensures collections are not empty

@AllArgsConstructor
@Data
@Builder // Allows building with SchemaDetails.builder()...build()
@NoArgsConstructor
// @JsonIgnoreProperties(ignoreUnknown = true) // Ignores extra fields in JSON
public class SchemaDetails {
    String description;
    @NotNull
    SchemaState schemaState;
    @NotNull
    SchemaType schemaType;
    SchemaValidationType validationType = SchemaValidationType.MATCHING;
    @NotEmpty // A schema must have at least one attribute (field)
    Set<SchemaAttribute> attributes; // The set of fields in the schema
    // ... other fields like transformationTargets, histories, tags

    @NotNull
    @Valid // Make sure the SchemaKey object itself is valid
    private SchemaKey schemaKey; // The ID card is part of the blueprint

    // ... other methods like getReferenceId(), addHistory()
}
```

Notice how `SchemaDetails` contains a field `private SchemaKey schemaKey;`. This shows the relationship: the `SchemaDetails` *is* the blueprint, and the `schemaKey` *identifies* which blueprint it is.

## Putting Them Together: A Simple Use Case

Let's think about our "User" schema again. How would you represent its definition using `SchemaKey` and `SchemaDetails`?

**Step 1: Define the `SchemaKey`**

You'd first create a `SchemaKey` that uniquely identifies this specific schema.

```java
// Example: Creating a SchemaKey for User v1
SchemaKey userSchemaKey = SchemaKey.builder()
    .orgId("my_company")
    .tenantId("default") // Or a specific tenant ID
    .namespace("user_management")
    .schemaName("User")
    .version("v1")
    .type("JSONSchema") // Or another schema type
    .build();

// This key uniquely identifies THIS specific User v1 JSONSchema definition
String referenceId = userSchemaKey.getReferenceId(); // Example: MY_COMPANY_DEFAULT_USER_MANAGEMENT_USER_V1
```

This `userSchemaKey` object is the unique handle for our User v1 blueprint.

**Step 2: Define the `SchemaDetails`**

Next, you'd define the `SchemaDetails` which *includes* this key and describes the schema's structure and rules. For a "User" schema, the attributes might include `name` (string), `age` (integer), and `email` (string). (We'll learn how to define these attributes in the next chapter).

```java
// Example: Creating SchemaDetails for User v1
// (Simplified - attributes definition is covered in the next chapter)
SchemaDetails userSchemaDetails = SchemaDetails.builder()
    .schemaKey(userSchemaKey) // Link the blueprint to its ID card
    .description("Schema for user profile data")
    .schemaState(SchemaState.ACTIVE) // Mark it as ready to use
    .schemaType(SchemaType.JSON_SCHEMA)
    .validationType(SchemaValidationType.MATCHING) // How data should match
    // .attributes(...) // Define fields like name, age, email here
    // .transformationTargets(...) // Define how to transform this data
    .build();

// This userSchemaDetails object NOW holds the full definition for the User v1 schema
```

So, you create the `SchemaKey` first to identify the schema, and then build the `SchemaDetails` object, making sure to include that `SchemaKey` within it.

## How Leia Uses SchemaKey and SchemaDetails (Simplified)

When you interact with Leia, say to store a new schema definition or retrieve an existing one, you'll work with these two concepts.

Let's imagine you want to store the `userSchemaDetails` we just created:

1.  You provide the `userSchemaDetails` object to Leia.
2.  Leia looks at the `schemaKey` inside `userSchemaDetails`.
3.  Leia uses the unique `referenceId` from the `schemaKey` to determine where to store this blueprint in its internal storage (like a database).
4.  Leia stores the entire `SchemaDetails` object associated with that `SchemaKey`.

Later, if you want to retrieve this schema:

1.  You provide *just* the `userSchemaKey` (the ID card) to Leia.
2.  Leia uses the `referenceId` from the `schemaKey` to look up the stored blueprint in its storage.
3.  Leia retrieves the full `SchemaDetails` object associated with that key.

Here's a very simple sequence diagram showing this flow:

```mermaid
sequenceDiagram
    participant UserApp
    participant LeiaAPI
    participant LeiaStorage

    UserApp->>LeiaAPI: Store SchemaDetails
    LeiaAPI->>LeiaAPI: Extract SchemaKey from SchemaDetails
    LeiaAPI->>LeiaAPI: Calculate referenceId from SchemaKey
    LeiaAPI->>LeiaStorage: Save SchemaDetails using referenceId as key
    LeiaStorage-->>LeiaAPI: Confirmation
    LeiaAPI-->>UserApp: Confirmation

    UserApp->>LeiaAPI: Retrieve Schema using SchemaKey
    LeiaAPI->>LeiaAPI: Calculate referenceId from SchemaKey
    LeiaAPI->>LeiaStorage: Fetch SchemaDetails by referenceId
    LeiaStorage-->>LeiaAPI: Return SchemaDetails
    LeiaAPI-->>UserApp: Return SchemaDetails
```

This diagram shows how the `SchemaKey` acts as the handle used to interact with the storage layer, while the `SchemaDetails` is the actual data being stored and retrieved.

Looking at the provided code snippets, you can see `SchemaKey` and `SchemaDetails` being used in various places:

*   `AerospikeRecord.java` and `StoredElasticRecord.java` (examples of storage records): Both contain a `SchemaKey` and fields that hold parts of the `SchemaDetails` (like `schemaState`, `schemaType`, `attributes`). This shows that storage mechanisms use the `SchemaKey` to organize and retrieve the `SchemaDetails` data.
    ```java
    // File: leia-aerospike/src/main/java/com/grookage/leia/aerospike/storage/AerospikeRecord.java
    // Simplified view of storage record
    public class AerospikeRecord {
        @NotNull SchemaKey schemaKey; // The ID card
        @NotNull SchemaState schemaState; // Part of the blueprint details
        SchemaType schemaType; // Part of the blueprint details
        @NotNull byte[] data; // The rest of the blueprint details (attributes, etc.) stored as bytes

        // ... uses schemaKey to get the unique referenceId
    }
    ```
    This record stores the `SchemaDetails` data (`schemaState`, `schemaType`, `data`) linked directly to its `SchemaKey`.
*   `CreateSchemaRequest.java` and `UpdateSchemaRequest.java` (examples of requests to Leia): These requests include the `SchemaKey` and many fields corresponding to `SchemaDetails` (`description`, `attributes`, etc.). This is how you tell Leia *which* schema you want to create or update and provide its blueprint details.
    ```java
    // File: leia-models/src/main/java/com/grookage/leia/models/schema/ingestion/CreateSchemaRequest.java
    // Simplified view of the request object
    public class CreateSchemaRequest {
        @NotNull
        @Valid
        private SchemaKey schemaKey; // The ID card for the schema being created
        @NotNull
        private SchemaType schemaType; // Part of the blueprint details being provided
        private String description; // Part of the blueprint details being provided
        @NotEmpty
        private Set<SchemaAttribute> attributes; // The fields - part of the blueprint
        // ... other fields like transformationTargets, data
    }
    ```
    When you send a request to Leia to create a schema, you send the `SchemaKey` *along with* the necessary fields to populate the `SchemaDetails`.

In essence, `SchemaKey` is the unique identifier used to find and manage a schema, while `SchemaDetails` is the payload – the actual definition and all its associated information – that Leia stores and provides.

## Conclusion

In this chapter, we learned about the two foundational concepts in Leia:

*   **`SchemaKey`**: The unique identifier for a specific version of a schema, acting like an ID card. It's built from organization, tenant, namespace, name, version, and type.
*   **`SchemaDetails`**: The complete definition or blueprint for a schema, containing its `SchemaKey`, attributes, state, history, and other details.

These two concepts work together: the `SchemaKey` identifies *which* `SchemaDetails` you are dealing with. Leia uses the `SchemaKey` internally to organize and retrieve the `SchemaDetails`.

Now that we understand how schemas are identified and represented at a high level, the next step is to look *inside* the `SchemaDetails` blueprint and understand what makes up the definition of the data structure itself – its fields or attributes.

Let's move on to [Chapter 2: SchemaAttribute](02_schemaattribute_.md).