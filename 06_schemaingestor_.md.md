Welcome back to the Leia tutorial! In the last few chapters, we've covered the building blocks of schema management:

*   [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md): Identifying schemas (`SchemaKey`) and holding their full definition (`SchemaDetails`).
*   [Chapter 2: SchemaAttribute](02_schemaattribute_.md): Defining the fields and structure within a schema.
*   [Chapter 3: SchemaBuilder](03_schemabuilder_.md): Automatically generating `SchemaDetails` from Java classes.
*   [Chapter 4: SchemaRepository](04_schemarepository_.md): Storing and retrieving schemas persistently using the `SchemaKey`.
*   [Chapter 5: SchemaRetriever](05_schemaretriever_.md): Efficiently accessing schemas from the repository, often using a cache, and enabling searching.

Now, suppose you've created a brand new schema definition using `SchemaBuilder` or by manually constructing a `SchemaDetails` object. You need to get this definition *into* Leia's central storage (`SchemaRepository`) so it can be used for validation, transformation, and retrieval. You might think, "Can't I just call `SchemaRepository.create(mySchemaDetails)`?"

While the `SchemaRepository` *does* handle the raw saving, adding or updating schema definitions in a real system often involves more than just writing to a database. You might need:

*   Validation of the new schema definition itself.
*   Tracking who made the change and when (history).
*   Applying specific business logic related to schema management.
*   Potentially involving an approval process (like a "maker-checker" workflow, where one person proposes a change and another approves it).

Simply writing directly to the repository bypasses these important steps.

## What Problem Are We Solving?

We need a controlled entry point for managing the lifecycle of schema definitions within Leia. We need a component that orchestrates the process of:

1.  Receiving requests to add or update schemas.
2.  Ensuring these requests go through necessary steps (validation, history logging, potential workflow).
3.  Ultimately, saving the approved schema definition to the `SchemaRepository`.
4.  Handling other lifecycle events like approving or rejecting proposed changes.

This controlled entry point is the job of the `SchemaIngestor`.

## Concept: SchemaIngestor - The Schema Permit Office

Think of `SchemaIngestor` as the "permit office" or "change management board" for your schema definitions. You don't just directly drop a new building blueprint into the city's archives; you submit it to the permit office. The office reviews it, maybe requires adjustments, gets necessary approvals, and only then officially files the approved blueprint.

Similarly, when you have a new or updated `SchemaDetails` that you want Leia to recognize and use, you submit it to the `SchemaIngestor`. The `SchemaIngestor` manages the process according to defined rules and workflows.

The key functions the `SchemaIngestor` manages are:

*   **Adding New Schemas:** Taking a `CreateSchemaRequest` and initiating the process to make it an officially recognized schema.
*   **Updating Existing Schemas:** Taking an `UpdateSchemaRequest` and initiating the process to revise an existing schema definition.
*   **Approving Schemas:** Taking a proposed schema change (identified by `SchemaKey`) and moving it from a pending state (like DRAFT) to an active state (like ACTIVE).
*   **Rejecting Schemas:** Taking a proposed schema change and discarding it.

The `SchemaIngestor` uses a behind-the-scenes mechanism involving *processors* to handle the specifics of each type of request (add, update, approve, reject). This allows Leia to potentially support different workflows or validation steps depending on the environment or configuration.

## Using the SchemaIngestor

You interact with `SchemaIngestor` by calling methods corresponding to the actions you want to perform (add, update, approve, reject). Each method typically requires the schema information (`CreateSchemaRequest`, `UpdateSchemaRequest`, or `SchemaKey`) and information about the user or system performing the action (`SchemaUpdater`).

First, you need an instance of `SchemaIngestor`. It needs to be configured with a way to find the right *processor* for each type of event, which is managed by a `SchemaProcessorHub`.

```java
import com.grookage.leia.core.ingestion.SchemaIngestor;
import com.grookage.leia.core.ingestion.hub.SchemaProcessorHub;
import com.grookage.leia.repository.SchemaRepository; // Needed by the hub
import com.grookage.leia.models.user.SchemaUpdater; // Represents the user/system performing the action
import java.util.function.Supplier;

// Example (Simplified): Setting up SchemaIngestor and its hub
Supplier<SchemaRepository> repoSupplier = () -> {
    // This supplier provides your configured SchemaRepository instance
    // Replace with your actual repository setup
    System.out.println("Ingestor hub is getting a SchemaRepository instance...");
    return new DummySchemaRepository(); // Using a dummy for example
};

// The hub wires up processors for different events (create, update, approve, reject)
SchemaProcessorHub processorHub = SchemaProcessorHub.of()
    .withRepositoryResolver(repoSupplier) // Tell the hub how to get the repository
    .build(); // Build the processors within the hub

// The SchemaIngestor is configured with the hub
SchemaIngestor<SchemaUpdater> schemaIngestor = new SchemaIngestor<SchemaUpdater>()
    .withProcessorHub(processorHub) // Tell the ingestor which hub to use
    .build(); // Build the ingestor

System.out.println("SchemaIngestor initialized.");
```

This setup shows the dependency chain: `SchemaIngestor` needs `SchemaProcessorHub`, and `SchemaProcessorHub` needs access to the `SchemaRepository`.

Now, let's use the `add` method to ingest a new schema. We'll need a `CreateSchemaRequest` (which you could get from `SchemaBuilder`, as shown in [Chapter 3](03_schemabuilder_.md), or build manually). We also need a `SchemaUpdater` object to represent who is adding the schema.

```java
import com.grookage.leia.core.ingestion.SchemaIngestor;
import com.grookage.leia.models.schema.ingestion.CreateSchemaRequest;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.user.SchemaUpdater;

// Assume schemaIngestor is initialized as above
// Assume you have a CreateSchemaRequest, e.g., for User v1
// For simplicity, let's create a minimal request directly
SchemaKey userKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("User").version("v1").type("JSONSchema").build();

CreateSchemaRequest createRequest = CreateSchemaRequest.builder()
    .schemaKey(userKey) // The unique key
    .description("Initial User schema")
    .schemaType(com.grookage.leia.models.schema.SchemaType.JSON_SCHEMA)
    .attributes(new java.util.HashSet<>()) // Add some dummy attributes (need at least one)
    // In a real case, this would come from SchemaBuilder or manual creation
    .build();

// Create a dummy SchemaUpdater to represent the user
SchemaUpdater currentUser = () -> "user123"; // Simple lambda returning a user ID

try {
    // Use the add method to submit the new schema definition
    SchemaDetails ingestedSchema = schemaIngestor.add(currentUser, createRequest);

    if (ingestedSchema != null) {
        System.out.println("Successfully ingested schema for key: " + ingestedSchema.getSchemaKey().getReferenceId());
        System.out.println("Schema State: " + ingestedSchema.getSchemaState()); // Often starts as DRAFT or CREATED
        System.out.println("History added? " + (ingestedSchema.getHistories() != null && !ingestedSchema.getHistories().isEmpty()));
    } else {
        System.out.println("Schema ingestion failed or returned null.");
    }
} catch (Exception e) {
    System.err.println("Error during schema ingestion: " + e.getMessage());
    // This could catch LeiaException or other errors from the process
}
```

When you call `schemaIngestor.add(currentUser, createRequest)`, the `SchemaIngestor` doesn't *directly* save the schema. Instead, it finds the appropriate *processor* for the `CREATE_SCHEMA` event (using the `SchemaProcessorHub`) and passes the request and user information to it. The processor then handles the actual validation, history logging, setting the initial state (often DRAFT or CREATED), and finally saving the resulting `SchemaDetails` to the `SchemaRepository`.

Similarly, you would use the other methods:

```java
// Example (Simplified): Updating a schema
import com.grookage.leia.models.schema.ingestion.UpdateSchemaRequest;

// Assume you have an UpdateSchemaRequest object
UpdateSchemaRequest updateRequest = UpdateSchemaRequest.builder()
    .schemaKey(userKey) // Key of schema to update
    // ... provide fields you want to change (e.g., description, add/remove attributes)
    .build();

// Ingestor finds the UPDATE_SCHEMA processor
SchemaDetails updatedSchema = schemaIngestor.update(currentUser, updateRequest);
if (updatedSchema != null) {
    System.out.println("Successfully submitted schema update for: " + updatedSchema.getSchemaKey().getReferenceId());
    // State might change to PENDING_APPROVAL
}

// Example (Simplified): Approving a schema (part of a workflow)
// Ingestor finds the APPROVE_SCHEMA processor
SchemaDetails approvedSchema = schemaIngestor.approve(currentUser, userKey);
if (approvedSchema != null) {
    System.out.println("Successfully approved schema for: " + approvedSchema.getSchemaKey().getReferenceId());
    // State might change to ACTIVE
}

// Example (Simplified): Rejecting a schema (part of a workflow)
// Ingestor finds the REJECT_SCHEMA processor
SchemaDetails rejectedSchema = schemaIngestor.reject(currentUser, userKey);
if (rejectedSchema != null) {
    System.out.println("Successfully rejected schema for: " + rejectedSchema.getSchemaKey().getReferenceId());
    // State might change to REJECTED or DEPRECATED
}
```

Each of these calls triggers a specific *processor* responsible for handling that particular schema lifecycle event (`SchemaEvent.CREATE_SCHEMA`, `SchemaEvent.UPDATE_SCHEMA`, `SchemaEvent.APPROVE_SCHEMA`, `SchemaEvent.REJECT_SCHEMA`).

## How SchemaIngestor Works Internally (Simplified)

The `SchemaIngestor` is relatively simple internally because it delegates most of the work. Its main role is to:

1.  Receive the user request (add, update, approve, reject).
2.  Create a `SchemaContext` object to hold all relevant information for the process (the request data, the `SchemaUpdater`, etc.).
3.  Determine the type of `SchemaEvent` (e.g., `CREATE_SCHEMA` for an `add` call).
4.  Ask the `SchemaProcessorHub` for the specific `SchemaProcessor` that handles this `SchemaEvent`.
5.  Call the `process` method on the retrieved `SchemaProcessor`, passing the `SchemaContext`.
6.  Retrieve the final `SchemaDetails` from the `SchemaContext` after the processor finishes and return it.

The real work happens inside the `SchemaProcessorHub` and the individual `SchemaProcessor` implementations.

*   **`SchemaProcessorHub`:** Acts as a factory. It holds a map linking each `SchemaEvent` (`CREATE_SCHEMA`, `UPDATE_SCHEMA`, etc.) to the correct `SchemaProcessor` instance. When asked for a processor, it looks up the map and returns the corresponding processor (or indicates if none is found). It's configured during setup to create instances of processors like `CreateSchemaProcessor`, `UpdateSchemaProcessor`, `ApproveSchemaProcessor`, etc., often injecting dependencies they need (like the `SchemaRepository`).
*   **`SchemaProcessor`:** This is an abstract class or interface. Concrete implementations (`CreateSchemaProcessor`, `UpdateSchemaProcessor`, etc.) contain the logic specific to their event. A `CreateSchemaProcessor`, for example, would:
    *   Get the `CreateSchemaRequest` and `SchemaUpdater` from the `SchemaContext`.
    *   Perform validation on the `CreateSchemaRequest`.
    *   Construct a `SchemaDetails` object from the request.
    *   Set the initial `schemaState` (e.g., DRAFT).
    *   Add a `SchemaHistoryItem` to the `SchemaDetails` to record the creation event and who did it.
    *   Use the `SchemaRepository` (obtained via its supplier) to `create` or `update` the `SchemaDetails`.
    *   Add the resulting `SchemaDetails` back into the `SchemaContext` so the `SchemaIngestor` can return it.

Let's look at a simple flow for an `add` request:

```mermaid
sequenceDiagram
    participant UserApp
    participant SchemaIngestor
    participant SchemaContext
    participant SchemaProcessorHub
    participant CreateSchemaProcessor
    participant SchemaRepository

    UserApp->>SchemaIngestor: add(updater, createRequest)
    SchemaIngestor->>SchemaContext: Create empty context
    SchemaIngestor->>SchemaContext: Add createRequest, updater to context
    SchemaIngestor->>SchemaProcessorHub: getProcessor(CREATE_SCHEMA)
    SchemaProcessorHub-->>SchemaIngestor: Return CreateSchemaProcessor
    SchemaIngestor->>CreateSchemaProcessor: process(schemaContext)
    CreateSchemaProcessor->>SchemaContext: Get createRequest, updater
    CreateSchemaProcessor->>CreateSchemaProcessor: Validate request
    CreateSchemaProcessor->>CreateSchemaProcessor: Build SchemaDetails (set state, add history)
    CreateSchemaProcessor->>SchemaRepository: create(SchemaDetails)
    SchemaRepository-->>CreateSchemaProcessor: Confirmation
    CreateSchemaProcessor->>SchemaContext: Add final SchemaDetails
    CreateSchemaProcessor-->>SchemaIngestor: Processing complete
    SchemaIngestor->>SchemaContext: Get final SchemaDetails
    SchemaIngestor-->>UserApp: Return SchemaDetails
```

This diagram shows how the `SchemaIngestor` acts as a dispatcher, setting up the context and then handing off the actual work to the correct processor provided by the hub.

Let's look at simplified code snippets:

From `SchemaIngestor.java`:

```java
// File: leia-core/src/main/java/com/grookage/leia/core/ingestion/SchemaIngestor.java
// ... imports

public class SchemaIngestor<U extends SchemaUpdater> {

    private SchemaProcessorHub processorHub;

    // Configuration method
    public SchemaIngestor<U> withProcessorHub(final SchemaProcessorHub schemaProcessorHub) {
        this.processorHub = schemaProcessorHub;
        return this;
    }

    // The 'add' method
    @SneakyThrows // Hides checked exceptions for simplicity in this example
    public SchemaDetails add(U schemaUpdater, CreateSchemaRequest createSchemaRequest) {
        // 1. Create SchemaContext and add inputs
        final var schemaContext = new SchemaContext();
        schemaContext.addContext(CreateSchemaRequest.class.getSimpleName(), createSchemaRequest);
        ContextUtils.addSchemaUpdaterContext(schemaContext, schemaUpdater); // Adds user info

        // 2. Get the correct processor from the hub for CREATE_SCHEMA event
        final var processor = processorHub.getProcessor(SchemaEvent.CREATE_SCHEMA)
                // Throw error if no processor is found (shouldn't happen with default setup)
                .orElseThrow((Supplier<Throwable>) () -> LeiaException.error(LeiaSchemaErrorCode.PROCESSOR_NOT_FOUND));

        // 3. Call the processor to handle the request
        processor.process(schemaContext);

        // 4. Get the resulting SchemaDetails from the context and return
        return schemaContext.getContext(SchemaDetails.class).orElse(null);
    }

    // Similar methods for update, approve, reject exist...
    @SneakyThrows
    public SchemaDetails update(U schemaUpdater, UpdateSchemaRequest updateRequest) {
        final var schemaContext = new SchemaContext();
        schemaContext.addContext(UpdateSchemaRequest.class.getSimpleName(), updateRequest);
        ContextUtils.addSchemaUpdaterContext(schemaContext, schemaUpdater);
        final var processor = processorHub.getProcessor(SchemaEvent.UPDATE_SCHEMA) // Get UPDATE processor
                .orElseThrow((Supplier<Throwable>) () -> LeiaException.error(LeiaSchemaErrorCode.PROCESSOR_NOT_FOUND));
        processor.process(schemaContext);
        return schemaContext.getContext(SchemaDetails.class).orElse(null);
    }

     @SneakyThrows
    public SchemaDetails approve(U schemaUpdater, SchemaKey schemaKey) {
        final var schemaContext = new SchemaContext();
        schemaContext.addContext(SchemaKey.class.getSimpleName(), schemaKey);
        ContextUtils.addSchemaUpdaterContext(schemaContext, schemaUpdater);
        final var processor = processorHub.getProcessor(SchemaEvent.APPROVE_SCHEMA) // Get APPROVE processor
                .orElseThrow((Supplier<Throwable>) () -> LeiaException.error(LeiaSchemaErrorCode.PROCESSOR_NOT_FOUND));
        processor.process(schemaContext);
        return schemaContext.getContext(SchemaDetails.class).orElse(null);
    }
    // ... etc.
}
```

This shows the pattern: receive inputs, build context, get processor from hub, call processor, get output from context.

From `SchemaProcessorHub.java`:

```java
// File: leia-core/src/main/java/com/grookage/leia/core/ingestion/hub/SchemaProcessorHub.java
// ... imports

public class SchemaProcessorHub {

    private final Map<SchemaEvent, SchemaProcessor> processors = Maps.newHashMap();
    private Supplier<SchemaRepository> repositorySupplier;

    // Factory method
    public static SchemaProcessorHub of() {
        return new SchemaProcessorHub();
    }

    // Configuration method for repository access
    public SchemaProcessorHub withRepositoryResolver(Supplier<SchemaRepository> repositorySupplier) {
        this.repositorySupplier = repositorySupplier;
        return this;
    }

    // Build method - sets up all known processors
    public SchemaProcessorHub build() {
        Preconditions.checkNotNull(repositorySupplier, "Schema Repository can't be null");
        // For each possible SchemaEvent (CREATE, UPDATE, etc.), build and register its processor
        Arrays.stream(SchemaEvent.values()).forEach(this::buildProcessor);
        return this;
    }

    // Helper method to build a specific processor based on event type
    public void buildProcessor(final SchemaEvent event) {
        // Uses a Visitor pattern (accept method) to create the right processor instance
        // based on the specific SchemaEvent enum value
        processors.putIfAbsent(event, event.accept(new SchemaEventVisitor<>() {
            @Override // Called for SchemaEvent.CREATE_SCHEMA
            public SchemaProcessor schemaCreate() {
                return CreateSchemaProcessor.builder()
                        .repositorySupplier(repositorySupplier) // Inject dependency
                        .build();
            }

            @Override // Called for SchemaEvent.UPDATE_SCHEMA
            public SchemaProcessor schemaUpdate() {
                return UpdateSchemaProcessor.builder()
                        .repositorySupplier(repositorySupplier)
                        .build();
            }
            // ... similar methods for schemaApprove, schemaReject ...
            @Override
            public SchemaProcessor schemaApprove() {
                 return ApproveSchemaProcessor.builder().repositorySupplier(repositorySupplier).build();
            }
             @Override
            public SchemaProcessor schemaReject() {
                 return RejectSchemaProcessor.builder().repositorySupplier(repositorySupplier).build();
            }
        }));
    }

    // The method SchemaIngestor calls to get a processor
    public Optional<SchemaProcessor> getProcessor(final SchemaEvent event) {
        return Optional.ofNullable(processors.get(event));
    }
}
```

This shows how the `SchemaProcessorHub` creates and holds instances of the different `SchemaProcessor` implementations, injecting the `repositorySupplier` they need.

From `SchemaProcessor.java` (abstract class):

```java
// File: leia-core/src/main/java/com/grookage/leia/core/ingestion/processors/SchemaProcessor.java
// ... imports

@SuperBuilder // Allows subclasses to inherit builder methods
@Data // Standard Lombok annotations
@AllArgsConstructor // Standard Lombok annotations
public abstract class SchemaProcessor {

    private final Supplier<SchemaRepository> repositorySupplier; // Access to repository

    // Abstract method that each specific processor implements
    public abstract void process(final SchemaContext schemaContext);

    // Helper method potentially used by processors to add history
    @SneakyThrows
    public void addHistory(SchemaContext context, SchemaDetails schemaDetails) {
        // Gets user info from the context
        final var userName = ContextUtils.getUser(context);
        final var email = ContextUtils.getEmail(context);
        final var userId = ContextUtils.getUserId(context);
        // Builds a history item
        final var configHistoryItem = SchemaHistoryItem.builder()
                .configUpdaterId(userId)
                .configUpdaterEmail(email)
                .configUpdaterName(userName)
                .timestamp(System.currentTimeMillis())
                .schemaEvent(name()) // Records the event type (Create, Update, etc.)
                .build();
        // Adds history item to the SchemaDetails object
        schemaDetails.addHistory(configHistoryItem);
    }

    // Each processor declares which event it handles
    public abstract SchemaEvent name();

    // 'fire' is just an alias for 'process' in the provided code
    public void fire(SchemaContext context) {
        process(context);
    }
}
```

This abstract class shows that each processor has access to the `repositorySupplier` and must implement the `process` method. It also provides a common utility method `addHistory` that processors can use to record schema changes. The `name()` method is used to identify which event the processor corresponds to.

Individual processors like `CreateSchemaProcessor` (not shown here, but exists in the source code) would extend `SchemaProcessor` and implement `process(SchemaContext)` with the specific logic for creating a schema, including validation and saving to the repository using `repositorySupplier.get().create(...)`.

## Benefits of Using SchemaIngestor

*   **Controlled Entry Point:** All schema changes go through a defined path.
*   **Workflow Enforcement:** Facilitates implementing workflows like draft/approval/active states.
*   **Separation of Concerns:** The `SchemaIngestor` handles *what* event is happening, and the specific `SchemaProcessors` handle *how* to process that event.
*   **Extensibility:** Custom processors could be added to the `SchemaProcessorHub` to introduce new schema lifecycle events or processing logic.
*   **History Tracking:** The process allows for automatically recording changes via the `addHistory` utility.

The `SchemaIngestor` is vital for managing schemas in a structured and governed way, ensuring that schema definitions in the `SchemaRepository` are valid and tracked.

## Conclusion

In this chapter, we learned about the `SchemaIngestor`, the component that acts as the controlled entry point for adding, updating, approving, and rejecting schema definitions in Leia.

We saw that:

*   `SchemaIngestor` takes requests (like `CreateSchemaRequest`, `UpdateSchemaRequest`) and user information (`SchemaUpdater`).
*   It uses a `SchemaProcessorHub` to find the correct `SchemaProcessor` for the specific `SchemaEvent` (CREATE, UPDATE, APPROVE, REJECT).
*   The individual `SchemaProcessor` implementations contain the logic for validation, history logging, state changes, and interaction with the `SchemaRepository`.
*   A `SchemaContext` object is used to pass data throughout the ingestion process.

With `SchemaIngestor`, you have a robust mechanism to manage the lifecycle of your schema blueprints. Once a schema is successfully ingested and marked as `ACTIVE`, it's ready to be used for processing data. The most common use case is validating data against the schema to ensure it conforms to the defined structure and rules.

Let's move on to [Chapter 7: LeiaSchemaValidator](07_leiaschemavalidator_.md) to see how Leia uses these stored schema definitions to validate your data.