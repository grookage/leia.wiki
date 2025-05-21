Welcome back to the Leia tutorial! In our journey so far, we've established how Leia manages the definitions of your data structures.

*   We learned about the fundamental concepts: [SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md) ([Chapter 1](01_schemakey___schemadetails_.md)) as the unique identifier and the full blueprint.
*   We dove into [SchemaAttribute](02_schemaattribute_.md) ([Chapter 2](02_schemaattribute_.md)), the building blocks defining the fields within a schema.
*   We saw how [SchemaBuilder](03_schemabuilder_.md) ([Chapter 3](03_schemabuilder_.md)) automates creating schema definitions from Java classes.
*   We explored [SchemaRepository](04_schemarepository_.md) ([Chapter 4](04_schemarepository_.md)) for persistent storage and [SchemaRetriever](05_schemaretriever_.md) ([Chapter 5](05_schemaretrieval_.md)) for efficient access to schemas.
*   And most recently, we understood [SchemaIngestor](06_schemaingestor_.md) ([Chapter 6](06_schemaingestor_.md)) as the controlled process for adding and updating schemas, and [LeiaSchemaValidator](07_leiaschemavalidator_.md) ([Chapter 7](07_leiaschemavalidator_.md)) for validating that your code or data matches a schema.

Now, imagine you have data coming into your system that perfectly matches your `UserEventV1` schema blueprint. This data includes fields like `userId`, `eventName`, `eventTimestamp`, and perhaps some detailed `userDetails`. That's great for the parts of your system designed to process `UserEventV1`.

But what if another part of your system, perhaps a customer profiling service, needs this user data, but it expects the data to conform to a completely *different* schema, say `CustomerProfileV1`? This target schema might have fields like `customerId`, `lastActivityTime`, and `profileDetails`.

The data is about the same core entity (a user), but the *structure* and *naming* of the fields are different. You need a way to automatically convert data from the `UserEventV1` format to the `CustomerProfileV1` format.

This is where **TransformationTarget** comes in!

## What Problem Are We Solving?

In complex systems, data often needs to flow between different services or applications that use slightly or even significantly different data structures (schemas) for the same logical information. Manually writing conversion code every time you need to transform data from one schema to another is time-consuming, error-prone, and hard to maintain, especially as schemas evolve.

We need a **declarative** way to define how data conforming to one source schema can be transformed into data conforming to one or more different target schemas. This definition should live alongside the schema itself, acting like built-in instructions for conversion.

`TransformationTarget` provides this capability by specifying a target schema and mapping rules from the source data's fields to the target data's fields.

## Concept: TransformationTarget - The Schema's Translation Guide

Think of `TransformationTarget` as a specific set of instructions attached to a source schema, explaining how to translate data following that source schema into the format required by a *particular* target schema.

A `TransformationTarget` isn't a separate schema on its own. Instead, it's a component that is part of a *source* schema's `SchemaDetails`. A single source schema can have multiple `TransformationTarget`s defined, meaning data following that source schema can potentially be transformed into data conforming to several different target schemas.

A `TransformationTarget` object contains the following key pieces of information:

1.  **`schemaKey`**: This is a [`SchemaKey`](01_schemakey___schemadetails_.md) object that uniquely identifies the *target* schema you want to transform the data into.
2.  **`transformers`**: This is a list of `AttributeTransformer` objects. Each `AttributeTransformer` specifies how to get data from a specific location in the source data (using JSONPath) and map it to a specific field in the target schema (using the target field's name).
3.  **`criteria` (Optional)**: An `Expression` (from the `json-rules` library) that acts as a condition. This transformation will *only* be performed if the source data payload satisfies this condition. This is useful if you have variations within a single source schema that require different transformations (e.g., an `Event` schema where different `eventName` values lead to different target formats).
4.  **`tags` (Optional)**: A list of strings to tag or categorize this specific transformation rule.

Let's look at the structure of the `TransformationTarget` class:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/schema/transformer/TransformationTarget.java
// ... imports and annotations like @Data, @Builder, @NoArgsConstructor, @AllArgsConstructor

public class TransformationTarget {

    @NotNull SchemaKey schemaKey; // Identifies the TARGET schema
    Expression criteria; // Condition for this transformation to apply
    @NotEmpty List<AttributeTransformer> transformers; // The mapping rules
    private List<String> tags; // Optional tags for the transformation

    // ... getters, setters, builder methods ...
}
```

Now let's look at the `AttributeTransformer` class, which defines the individual mapping rules:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/schema/transformer/AttributeTransformer.java
// ... imports and annotations like @Data, @Builder, @NoArgsConstructor, @AllArgsConstructor

public class AttributeTransformer {

    @NotEmpty String attributeName; // The name of the field in the TARGET schema
    @NotEmpty String transformationPath; // JSONPath to extract data from the SOURCE data
    boolean serialize; // Often indicates if the mapped value needs serialization (less critical for basic mapping)

    // ... getters, setters, builder methods ...
}
```

The `transformationPath` uses [JSONPath](https://github.com/json-path/JsonPath) expressions. JSONPath is a query language for JSON, similar to XPath for XML. It allows you to specify paths to elements within a JSON document. For beginners, the most important part is that `$` represents the root of the JSON, and `$.fieldName` accesses a field at the root. `$.parentObject.nestedField` accesses a field within a nested object.

## Use Case: Defining a Transformation from UserEventV1 to CustomerProfileV1

Let's define how to transform data from a `UserEventV1` source schema to a `CustomerProfileV1` target schema.

Imagine our simplified source `UserEventV1` data looks like this (in JSON):

```json
{
  "userId": "user123",
  "eventName": "LoggedIn",
  "eventTimestamp": 1678886400000, // milliseconds since epoch
  "userDetails": {
    "email": "user@example.com",
    "name": "Alice Wonderland",
    "age": 30
  }
}
```

And our target `CustomerProfileV1` schema expects data like this:

```json
{
  "customerId": "user123",
  "lastActivityTime": 1678886400000,
  "profileDetails": {
    "email": "user@example.com",
    "fullName": "Alice Wonderland" // Note: name -> fullName
  }
  // Note: age is not in the target schema
}
```

We need to:
*   Map `userId` from the source to `customerId` in the target.
*   Map `eventTimestamp` from the source to `lastActivityTime` in the target.
*   Map the `userDetails` object from the source to `profileDetails` in the target.
*   Within `userDetails`/`profileDetails`, map `name` to `fullName`. Note that `age` is not mapped.

First, define the [`SchemaKey`](01_schemakey___schemadetails_.md) for the target schema (`CustomerProfileV1`).

```java
import com.grookage.leia.models.schema.SchemaKey;

SchemaKey customerProfileKey = SchemaKey.builder()
    .orgId("my_company")
    .tenantId("default")
    .namespace("customer")
    .schemaName("CustomerProfile")
    .version("v1")
    .type("JSONSchema")
    .build();

System.out.println("Target Schema Key created: " + customerProfileKey.getReferenceId());
```

Next, define the `AttributeTransformer`s to map the fields.

*   `userId` (source path `$.userId`) to `customerId` (target name).
*   `eventTimestamp` (source path `$.eventTimestamp`) to `lastActivityTime` (target name).
*   `userDetails` (source path `$.userDetails`) to `profileDetails` (target name).

```java
import com.grookage.leia.models.schema.transformer.AttributeTransformer;
import java.util.List;

AttributeTransformer userIdTransformer = AttributeTransformer.builder()
    .attributeName("customerId") // Name in the target schema
    .transformationPath("$.userId") // Path in the source data
    .build(); // Omit serialize for simplicity

AttributeTransformer timestampTransformer = AttributeTransformer.builder()
    .attributeName("lastActivityTime")
    .transformationPath("$.eventTimestamp")
    .build();

AttributeTransformer userDetailsTransformer = AttributeTransformer.builder()
    .attributeName("profileDetails")
    .transformationPath("$.userDetails")
    .build();

List<AttributeTransformer> transformers = List.of(userIdTransformer, timestampTransformer, userDetailsTransformer);

System.out.println("Defined " + transformers.size() + " attribute transformers.");
```
*Note:* The mapping for nested fields like `name` -> `fullName` within the `userDetails`/`profileDetails` object is typically handled *automatically* by Leia's transformation engine if the *target* schema (`CustomerProfileV1`) defines `profileDetails` as an `ObjectAttribute` with nested attributes named `email` and `fullName`, and the *source* path `$.userDetails` provides an object with fields `email` and `name`. Leia will often attempt to map fields with the same name or use further nested `AttributeTransformer`s if supported by the full transformation logic (which isn't fully detailed in these minimal models). For this beginner overview, focus on the top-level mapping.

Now, assemble these into a `TransformationTarget` object. We'll add an optional `criteria` condition, perhaps only transforming if the `eventName` is "LoggedIn". (This requires importing the `json-rules` `Expression` class and building an expression).

```java
import com.grookage.leia.models.schema.transformer.TransformationTarget;
import io.appform.jsonrules.Expression;
import io.appform.jsonrules.builder.JsonRule; // Assuming JsonRule is used to build Expression

// Build a simple JSON Rules expression: check if $.eventName equals "LoggedIn"
// In a real scenario, you'd use JsonRule builders or parse a rule string
Expression loginEventCriteria = JsonRule.eq("eventName", "LoggedIn").getExpression();

TransformationTarget profileTransformationTarget = TransformationTarget.builder()
    .schemaKey(customerProfileKey) // Target schema key
    .transformers(transformers) // List of attribute mappings
    .criteria(loginEventCriteria) // Only apply if eventName is "LoggedIn"
    .tags(List.of("customer_update", "profile")) // Optional tags
    .build();

System.out.println("Transformation Target created for schema: " + profileTransformationTarget.getSchemaKey().getReferenceId());
System.out.println("Transformation has criteria: " + (profileTransformationTarget.getCriteria() != null));
```

Finally, this `profileTransformationTarget` object is added to the `transformationTargets` set within the `SchemaDetails` object for the *source* schema (`UserEventV1`).

```java
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.schema.engine.SchemaState;
import java.util.Set;
import java.util.HashSet;

// Assume you have the SchemaKey for the source schema (UserEventV1)
SchemaKey userEventKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("UserEvent").version("v1").type("JSONSchema").build();

// Assume you have created other SchemaDetails fields (attributes for UserEventV1)
// ... create SchemaAttributes for userId, eventName, eventTimestamp, userDetails ...
Set<com.grookage.leia.models.attributes.SchemaAttribute> userEventAttributes = new HashSet<>();
// userEventAttributes.add(...); // Add source attributes here

// Create the SchemaDetails for the source schema (UserEventV1)
SchemaDetails userEventSchemaDetails = SchemaDetails.builder()
    .schemaKey(userEventKey) // Key for the SOURCE schema
    .description("Schema for user events")
    .schemaState(SchemaState.ACTIVE)
    .schemaType(com.grookage.leia.models.schema.SchemaType.JSON_SCHEMA)
    .attributes(userEventAttributes) // Attributes of the source schema
    // Add the transformation target to the source schema's details
    .transformationTargets(Set.of(profileTransformationTarget))
    .build();

System.out.println("Source Schema Details created with " + userEventSchemaDetails.getTransformationTargets().size() + " transformation target.");
```

This `userEventSchemaDetails` object, containing the `profileTransformationTarget`, would then be ingested into Leia using the [SchemaIngestor](06_schemaingestor_.md).

## How Leia Uses TransformationTarget Internally

When data arrives that is associated with a source schema (e.g., a message includes the source `SchemaKey`), Leia performs the following steps to potentially generate transformed messages:

1.  **Retrieve Source Schema:** Leia uses the source `SchemaKey` to retrieve the `SchemaDetails` of the incoming data from the [`SchemaRetriever`](05_schemaretrieval_.md).
2.  **Check Transformation Targets:** Leia looks at the `transformationTargets` set within the source `SchemaDetails`.
3.  **Iterate Targets:** For each `TransformationTarget` defined in the set:
    *   **Check Criteria:** If the `TransformationTarget` has a `criteria` defined, Leia evaluates that `Expression` against the source data payload (e.g., the JSON message).
    *   **Evaluate Criteria Result:** If the criteria is met (or if there is no criteria defined), Leia proceeds with this transformation target. If the criteria is *not* met, this target is skipped, and Leia moves to the next one.
    *   **Retrieve Target Schema:** Leia retrieves the `SchemaDetails` for the *target* schema using the `schemaKey` defined in the `TransformationTarget`. This target schema is important for understanding the required structure and potentially validating the output.
    *   **Perform Attribute Mapping:** Leia iterates through the `List<AttributeTransformer>` within the `TransformationTarget`. For each `AttributeTransformer`:
        *   It uses the `transformationPath` (JSONPath) to extract the value from the *source* data payload.
        *   It takes the extracted value and prepares to place it at the location specified by the `attributeName` in a *new* target data structure.
    *   **Build Target Data Structure:** Leia constructs a new data payload (often a JSON object) based on the target schema structure and the values extracted via the transformers. It might perform type conversions as needed based on the target schema's `SchemaAttribute` definitions.
    *   **Validate Target Data (Optional but recommended):** Leia might validate the newly created target data payload against the *target* schema (`SchemaDetails` retrieved earlier) to ensure the transformation was successful and the resulting data conforms to the target blueprint. This often happens by attempting to map the resulting data into a Java class associated with the target schema (if one was validated by the `LeiaSchemaValidator`).
    *   **Produce Target Message:** If the transformation and optional validation are successful, Leia creates a new message object (e.g., a `LeiaMessage`) containing the transformed data payload and the target `SchemaKey`.
4.  **Collect Results:** Leia collects all the successfully transformed messages from all the matching `TransformationTarget`s. A single incoming source message can result in zero, one, or multiple outgoing transformed messages, depending on the number of transformation targets defined on the source schema and which criteria are met.

Here is a simple sequence diagram illustrating the transformation process for one target:

```mermaid
sequenceDiagram
    participant SourceData
    participant SourceSchemaDetails
    participant TransformationTarget
    participant JSONPathEngine
    participant TargetSchemaDetails
    participant TransformationLogic
    participant TargetMessage

    SourceData->>SourceSchemaDetails: Incoming data references SourceSchemaKey
    SourceSchemaDetails-->>TransformationTarget: Get list of TransformationTargets
    loop For each TransformationTarget
        TransformationTarget->>SourceData: Check criteria (if any)
        alt Criteria met or no criteria
            TransformationTarget->>TargetSchemaDetails: Get TargetSchemaDetails (via SchemaKey in target)
            TransformationTarget->>TransformationLogic: Process transformers
            loop For each AttributeTransformer
                TransformationLogic->>JSONPathEngine: Extract value using transformationPath from SourceData
                JSONPathEngine-->>TransformationLogic: Return extracted value
                TransformationLogic->>TransformationLogic: Map value to attributeName
            end
            TransformationLogic->>TransformationLogic: Build Target Data Structure
            TransformationLogic->>TargetSchemaDetails: Validate Target Data (optional)
            TransformationLogic-->>TargetMessage: Create Target Message
        end
    end
```

This diagram shows the flow from the source data/schema, iterating through transformation targets, applying criteria, using JSONPath to extract data based on `AttributeTransformer` rules, and finally building the target message.

The code snippet from `LeiaMessageProduceClient.java` provided earlier shows parts of this logic:

*   `sourceSchemaDetails.getTransformationTargets()`: Accessing the set of targets from the source schema.
*   `transformationTargets.forEach(...)`: Iterating through each target.
*   `createMessage(...)`: A method likely implementing the core logic for a single target.
*   `validTarget(...)`: A method that checks if the `criteria` (if any) and potentially other conditions are met for a target.
*   `JsonPath.using(configuration).parse(messageRequest.getMessage())`: Parsing the source message payload to enable JSONPath extraction.
*   `MessageTransformerUtils.transformMessage(...)`: This utility class/method (not shown in full detail here) contains the core logic for applying the `AttributeTransformer` list, using JSONPath to extract data, and building the target structure.
*   `getSchemaValidator().getKlass(...)` and `getMapper().convertValue(responseObject, registeredKlass)`: This part shows retrieving the validated Java class for the *target* schema and attempting to convert the transformed data into it, which serves as a form of validation against the target schema's expected structure and types.

## Benefits of Using TransformationTarget

*   **Declarative Mapping:** Transformation rules are defined as data (within `SchemaDetails`), not hardcoded logic. This makes them easier to read, manage, and update.
*   **Centralized Definition:** Transformation rules live alongside the schema definitions in Leia's repository.
*   **Multiple Targets:** A single source schema can define transformations to many different target schemas.
*   **Conditional Transformation:** The optional `criteria` allows for dynamic selection of which transformations apply based on the source data content.
*   **Reusability:** Once defined, the transformation can be applied consistently whenever data conforming to the source schema needs to be converted for a specific target.

## Conclusion

In this chapter, we learned about `TransformationTarget`, a crucial concept in Leia that enables defining how data conforming to one schema can be converted into data conforming to another.

We saw that:

*   `TransformationTarget` is part of a *source* schema's `SchemaDetails`.
*   It specifies the target schema via its `SchemaKey`.
*   It contains a list of `AttributeTransformer` objects that map fields from the source data (using JSONPath) to fields in the target schema.
*   An optional `criteria` allows conditional application of the transformation based on the source data.
*   Leia uses the `TransformationTarget` definitions to automatically extract data from source payloads and build new payloads conforming to the target schemas.

`TransformationTarget` is a key component in enabling data interoperability between services using different data models, allowing Leia to generate multiple transformed messages from a single incoming message. But how are these transformed messages actually *used* or sent to other parts of the system?

That's the topic of our next chapter. Let's move on to [Chapter 9: LeiaMessageProduceClient](09_leiamessageproduceclient_.md).