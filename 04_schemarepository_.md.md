Welcome back to the Leia tutorial! In our previous chapters, we've built up the foundational concepts:

*   In [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md), we learned how `SchemaKey` uniquely identifies a schema definition and `SchemaDetails` holds the complete blueprint.
*   In [Chapter 2: SchemaAttribute](02_schemaattribute_.md), we explored how `SchemaAttribute` defines the individual fields within a schema blueprint, including complex nested structures.
*   In [Chapter 3: SchemaBuilder](03_schemabuilder_.md), we saw how `SchemaBuilder` can automatically generate the complex `SchemaDetails` (wrapped in a `CreateSchemaRequest`) from your existing Java classes annotated with `@SchemaDefinition`.

So now you know how to define what your data looks like (`SchemaDetails` with `SchemaAttributes`) and how to easily create these definitions from code (`SchemaBuilder`). But once you have this detailed blueprint (the `SchemaDetails` object), where do you keep it? How does Leia access these definitions when it needs to validate data or perform transformations?

This is where the `SchemaRepository` comes in!

## What Problem Are We Solving?

Imagine you've used `SchemaBuilder` to create dozens of `SchemaDetails` objects, representing all the different types of data your applications handle (Users, Orders, Products, Events, etc.). These `SchemaDetails` objects are currently just in memory or in files where you defined them. For Leia to be truly useful, it needs a central place where *all* schema definitions are stored and readily available whenever they're needed by any part of your system.

You need a reliable way to:

1.  **Save** new schema definitions (`SchemaDetails`).
2.  **Update** existing schema definitions when they change.
3.  **Retrieve** a specific schema definition when you know its unique ID (`SchemaKey`).
4.  (Later, in [Chapter 5](05_schemaretriever_.md), you'll need to search for schemas based on criteria, but the repository is the foundation for this).

The `SchemaRepository` provides this central storage and management capability.

## Concept: SchemaRepository - The Central Schema Library

Think of the `SchemaRepository` as the main library or database where all your Leia schema blueprints (`SchemaDetails`) are kept safe and organized. It's the component responsible for the fundamental operations of persistence: creating, reading, updating (CRUD) your schema definitions.

The key features of the `SchemaRepository` are:

*   **Central Storage:** It provides a single, reliable location for all schema definitions across your system.
*   **Persistence:** Schemas are stored durably, surviving application restarts.
*   **Key-Based Access:** The primary way to get a specific schema back from the repository is by using its unique identifier, the `SchemaKey`. Leia uses the `SchemaKey.getReferenceId()` internally as the look-up key in the underlying database.
*   **Backend Agnostic:** Leia is designed to work with different types of databases (like Aerospike or Elasticsearch) for storing schemas. The `SchemaRepository` is an interface, and different implementations connect to different databases. You choose the implementation that fits your infrastructure.

In short, `SchemaRepository` is the gatekeeper for schema storage.

## Using the SchemaRepository

You interact with the `SchemaRepository` through a simple interface that defines the basic operations.

Here's what the `SchemaRepository` interface looks like (simplified):

```java
// File: leia-repository/src/main/java/com/grookage/leia/repository/SchemaRepository.java
package com.grookage.leia.repository;

import com.grookage.leia.models.request.SearchRequest; // Used for searching (covered later)
import com.grookage.leia.models.schema.SchemaDetails; // The blueprint we store/retrieve
import com.grookage.leia.models.schema.SchemaKey; // The ID card used for lookup

import java.util.List;
import java.util.Optional; // Represents a result that might be missing

public interface SchemaRepository {

    // Checks if a schema with a specific key exists (e.g., in CREATED state)
    boolean createdRecordExists(final SchemaKey schemaKey);

    // Saves a new schema definition
    void create(final SchemaDetails schema);

    // Updates an existing schema definition
    void update(final SchemaDetails schema);

    // Retrieves a specific schema definition using its key
    Optional<SchemaDetails> get(final SchemaKey schemaKey);

    // Finds schemas based on search criteria (covered in SchemaRetriever)
    List<SchemaDetails> getSchemas(final SearchRequest searchRequest);
}
```

This interface defines the contract. Any database backend that wants to work with Leia schemas must provide a class that implements this `SchemaRepository` interface.

Let's imagine you have used `SchemaBuilder` to create a `CreateSchemaRequest` (which contains the `SchemaKey` and `SchemaDetails`) for our User v1 schema from the previous chapters.

Now you want to save it using a `SchemaRepository`. First, you need an instance of a concrete implementation, like `AerospikeRepository` or `ElasticRepository`. How you get this instance depends on how your application is set up (e.g., dependency injection), but let's assume you have one:

```java
// Example (Simplified): Getting an instance of the repository
// In a real app, this would likely be injected
// Requires specific Aerospike or Elastic config
// AerospikeConfig aerospikeConfig = ...; // Setup your config
// SchemaRepository schemaRepository = new AerospikeRepository(aerospikeConfig);

// Or for Elastic:
// ElasticConfig elasticConfig = ...; // Setup your config
// SchemaRepository schemaRepository = new ElasticRepository(elasticConfig);

// For this example, let's just pretend we have a repository instance
SchemaRepository schemaRepository = // ... get your repository instance ... ;
```

Now, let's use the `create` method to save a new schema definition:

```java
import com.grookage.leia.repository.SchemaRepository;
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.schema.SchemaKey;
// ... other necessary imports (SchemaBuilder, etc.)

// Assume you have already built a SchemaDetails object, perhaps using SchemaBuilder
// For simplicity, let's just create a minimal one here (you'd normally use SchemaBuilder)
SchemaKey userKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("User").version("v1").type("JSONSchema").build();

SchemaDetails userSchemaDetails = SchemaDetails.builder()
    .schemaKey(userKey)
    .description("User profile schema")
    .schemaState(com.grookage.leia.models.schema.engine.SchemaState.ACTIVE) // Make sure state is imported
    // ... add attributes, etc. (omitted for brevity, built by SchemaBuilder)
    .build();

try {
    // Use the create method to save the schema in the repository
    schemaRepository.create(userSchemaDetails);
    System.out.println("Schema saved successfully for key: " + userKey.getReferenceId());
} catch (Exception e) {
    System.err.println("Failed to save schema: " + e.getMessage());
}
```

This `create` call tells the repository to take the `userSchemaDetails` object and store it. The repository implementation will use the `schemaKey` inside `userSchemaDetails` to figure out how to store it uniquely.

Later, if another part of your application needs this specific User v1 schema, it can ask the `SchemaRepository` for it using just the `SchemaKey`:

```java
import com.grookage.leia.repository.SchemaRepository;
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.schema.SchemaKey;
import java.util.Optional;

// Assume you have the same repository instance and the userKey object
SchemaRepository schemaRepository = // ... get your repository instance ... ;

// Create the SchemaKey for the schema you want to retrieve
SchemaKey keyToRetrieve = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("User").version("v1").type("JSONSchema").build();

// Use the get method to retrieve the schema
Optional<SchemaDetails> retrievedSchemaOptional = schemaRepository.get(keyToRetrieve);

if (retrievedSchemaOptional.isPresent()) {
    SchemaDetails retrievedSchema = retrievedSchemaOptional.get();
    System.out.println("Successfully retrieved schema for key: " + keyToRetrieve.getReferenceId());
    System.out.println("Description: " + retrievedSchema.getDescription());
    // You can now access retrievedSchema.getAttributes(), etc.
} else {
    System.out.println("Schema not found for key: " + keyToRetrieve.getReferenceId());
}
```

The `get` method returns an `Optional<SchemaDetails>`. This is because the schema might not exist in the repository for the given key (maybe it was never created, or the key was mistyped). `Optional` is a standard Java way to handle values that might be absent.

The `update` method works similarly to `create`, taking a `SchemaDetails` object. If a schema with that key already exists, it will be overwritten or modified depending on the underlying database and implementation.

## How SchemaRepository Works Internally (Simplified)

At its core, a `SchemaRepository` implementation (like `AerospikeRepository` or `ElasticRepository`) needs to translate Leia's `SchemaDetails` and `SchemaKey` objects into a format and structure that its specific database backend can understand and store.

Here's a simplified view of the process:

1.  **Serialization:** When you call `create` or `update` with a `SchemaDetails` object, the repository implementation needs to turn that complex Java object into a format suitable for database storage, like a byte array or a JSON string. This process is called serialization.
2.  **Key Generation:** The repository uses the `SchemaKey` within the `SchemaDetails` object to generate a unique identifier for storage. Crucially, Leia's `SchemaKey` has a `getReferenceId()` method (as seen in [Chapter 1](01_schemakey___schemadetails_.md)) which produces a single, consistent string ID (like "MY_COMPANY_DEFAULT_USER_V1"). This `referenceId` is typically used as the primary key or document ID in the underlying database.
3.  **Database Operation:** The repository then performs the database's native 'save' or 'update' operation, using the `referenceId` as the key and the serialized `SchemaDetails` as the value/document content.
4.  **Retrieval:** When you call `get` with a `SchemaKey`, the repository calculates the `referenceId` from the key. It then performs the database's native 'fetch' operation using that `referenceId`.
5.  **Deserialization:** If the database finds data for that `referenceId`, the repository retrieves the stored content (byte array or JSON). It then needs to convert it back into a Java `SchemaDetails` object. This process is called deserialization.
6.  **Return:** The deserialized `SchemaDetails` object (wrapped in an `Optional`) is returned to the caller.

Let's visualize this simple flow with a diagram:

```mermaid
sequenceDiagram
    participant UserApp
    participant SchemaRepository
    participant StorageBackend

    UserApp->>SchemaRepository: create(SchemaDetails)
    SchemaRepository->>SchemaRepository: Get SchemaKey
    SchemaRepository->>SchemaRepository: Calculate referenceId
    SchemaRepository->>SchemaRepository: Serialize SchemaDetails
    SchemaRepository->>StorageBackend: Save data (referenceId, serialized_details)
    StorageBackend-->>SchemaRepository: Confirmation
    SchemaRepository-->>UserApp: Confirmation

    UserApp->>SchemaRepository: get(SchemaKey)
    SchemaRepository->>SchemaRepository: Calculate referenceId
    SchemaRepository->>StorageBackend: Fetch data (referenceId)
    StorageBackend-->>SchemaRepository: Return serialized_details
    SchemaRepository->>SchemaRepository: Deserialize serialized_details
    SchemaRepository-->>UserApp: Return Optional<SchemaDetails>
```

This diagram shows how the `SchemaRepository` acts as an intermediary, handling the conversion and using the `referenceId` to talk to the actual database storage.

Let's look at snippets from the `AerospikeRepository` and `ElasticRepository` implementations to see this in code.

Here's how `AerospikeRepository` handles conversion and saving:

```java
// File: leia-aerospike/src/main/java/com/grookage/leia/aerospike/repository/AerospikeRepository.java
// ... imports

public class AerospikeRepository implements SchemaRepository {
    // ... constructor and aerospikeManager field ...

    @SneakyThrows // Lombok annotation to simplify exception handling
    private AerospikeRecord toStorageRecord(SchemaDetails schemaDetails) {
        // Uses a utility mapper (likely Jackson) to convert SchemaDetails object to bytes
        byte[] data = MapperUtils.mapper().writeValueAsBytes(schemaDetails);
        return AerospikeRecord.builder()
                .data(data) // Store the serialized bytes
                .schemaState(schemaDetails.getSchemaState())
                .schemaKey(schemaDetails.getSchemaKey()) // Also stores the key components
                .build();
    }

    @SneakyThrows
    private SchemaDetails toConfigDetails(AerospikeRecord aerospikeRecord) {
        // Converts bytes back into SchemaDetails object
        return MapperUtils.mapper().readValue(aerospikeRecord.getData(), SchemaDetails.class);
    }

    @Override
    public void create(SchemaDetails configDetails) {
        // Converts SchemaDetails to the storage record format
        AerospikeRecord recordToSave = toStorageRecord(configDetails);
        // Uses the AerospikeManager to save the record
        // (The manager internally uses schemaKey.getReferenceId() for the Aerospike key)
        aerospikeManager.save(recordToSave);
    }

    @Override
    public Optional<SchemaDetails> get(SchemaKey schemaKey) {
        // Uses the AerospikeManager to get the record using the reference ID
        // (aerospikeManager.getRecord internally calls schemaKey.getReferenceId())
        return aerospikeManager.getRecord(schemaKey.getReferenceId())
                // If a record is found, convert it back to SchemaDetails
                .map(this::toConfigDetails);
    }
    // ... other methods
}
```

This shows that the `AerospikeRepository` serializes the `SchemaDetails` into a `byte[]` and stores it via `aerospikeManager.save`. The `aerospikeManager` (which talks to the Aerospike database) is responsible for using `schemaKey.getReferenceId()` as the key to store and retrieve this data. When getting, it fetches the bytes and deserializes them back into `SchemaDetails`.

The `ElasticRepository` works on the same principle but serializes the data differently (often as a JSON-like document structure rather than a single byte array holding the whole object) and uses Elasticsearch's client library:

```java
// File: leia-elastic/src/main/java/com/grookage/leia/elastic/repository/ElasticRepository.java
// ... imports

public class ElasticRepository implements SchemaRepository {
    // ... constructor and elastic client fields ...

    private StoredElasticRecord toStorageRecord(final SchemaDetails schemaDetails) {
        // Maps relevant fields from SchemaDetails directly into a StoredElasticRecord
        // Elasticsearch typically stores structured JSON documents
        final var schemaKey = schemaDetails.getSchemaKey();
        return StoredElasticRecord.builder()
                .orgId(schemaKey.getOrgId()) // Map key fields
                .namespace(schemaKey.getNamespace())
                // ... map other key fields ...
                .schemaState(schemaDetails.getSchemaState()) // Map details fields
                .schemaType(schemaDetails.getSchemaType())
                // ... map attributes, transformationTargets, etc. ...
                .build();
    }

    private SchemaDetails toSchemaDetails(final StoredElasticRecord storedElasticRecord) {
        // Maps fields from the retrieved Elastic document (StoredElasticRecord)
        // back into a SchemaDetails object
        return SchemaDetails.builder()
                .schemaKey(storedElasticRecord.getSchemaKey()) // Map key fields back
                .schemaState(storedElasticRecord.getSchemaState()) // Map details fields back
                // ... map attributes, transformationTargets, etc. ...
                .build();
    }

    @Override
    @SneakyThrows
    public void create(SchemaDetails schema) {
        // Converts SchemaDetails to the Elasticsearch storage record format
        StoredElasticRecord documentToSave = toStorageRecord(schema);
        final var createDocument = new IndexRequest.Builder<>()
                .document(documentToSave) // Store the mapped document
                .index(schemaIndex) // Specify the Elasticsearch index (like a table)
                .id(schema.getReferenceId()) // Use referenceId as the Elasticsearch document ID
                // ... other Elastic-specific settings ...
                .build();
        client.index(createDocument); // Use the Elasticsearch client to index (save)
    }

    @Override
    @SneakyThrows
    public Optional<SchemaDetails> get(SchemaKey schemaKey) {
        final var getResponse = client.get(
            // Use referenceId to fetch the document by its ID
            req -> req.index(schemaIndex).id(schemaKey.getReferenceId()),
            StoredElasticRecord.class // Tell Elastic client what Java class to map to
        );
        // Get the source document (if found) and map it back to SchemaDetails
        return Optional.ofNullable(getResponse.source()).map(this::toSchemaDetails);
    }
    // ... other methods
}
```

The `ElasticRepository` maps the `SchemaDetails` fields more directly into a `StoredElasticRecord` object, which the Elasticsearch client then serializes into a JSON document for storage. Again, the `schema.getReferenceId()` is used as the unique `id` for the document in Elasticsearch. Retrieval involves fetching by this `id` and mapping the retrieved document back to `SchemaDetails`.

These examples highlight that while the *implementations* differ based on the database (Aerospike vs. Elasticsearch), their goal is the same: save and retrieve `SchemaDetails` using the `SchemaKey.getReferenceId()` as the persistent identifier, providing the standard `SchemaRepository` interface to the rest of Leia.

## Conclusion

In this chapter, we learned about the `SchemaRepository`, the central component responsible for storing and managing Leia schema definitions (`SchemaDetails`).

We saw that:

*   `SchemaRepository` provides the basic create, update, and get operations for `SchemaDetails`.
*   It uses the `SchemaKey` (specifically its `getReferenceId()`) as the unique identifier for storing and retrieving schemas.
*   Leia supports different backend databases (like Aerospike and Elasticsearch) via different implementations of the `SchemaRepository` interface.
*   Internally, implementations serialize `SchemaDetails` for storage and deserialize it upon retrieval, using the `referenceId` as the storage key.

The `SchemaRepository` is essential because it makes schema definitions persistent and centrally accessible. However, what if you don't know the *exact* `SchemaKey` (version, tenant, etc.) but need to find a schema that matches certain criteria, like "all active schemas for 'my_company' in the 'user' namespace"? You can't use the `get(SchemaKey)` method directly.

This task of finding schemas based on flexible criteria is handled by the next component we'll explore. Let's move on to [Chapter 5: SchemaRetriever](05_schemaretriever_.md).