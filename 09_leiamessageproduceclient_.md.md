Welcome back to the Leia tutorial! In our previous chapters, we've covered a lot about defining and managing your data structures:

*   [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md): Identifying schema versions and holding their full blueprints.
*   [Chapter 2: SchemaAttribute](02_schemaattribute_.md): Defining the individual fields and nested structures within a schema.
*   [Chapter 3: SchemaBuilder](03_schemabuilder_.md): Automatically creating schema definitions from Java classes.
*   [Chapter 4: SchemaRepository](04_schemarepository_.md): Storing and managing schemas persistently.
*   [Chapter 5: SchemaRetriever](05_schemaretrieval_.md): Efficiently retrieving schemas, often using a cache.
*   [Chapter 6: SchemaIngestor](06_schemaingestor_.md): The controlled process for adding and updating schemas.
*   [Chapter 7: LeiaSchemaValidator](07_leiaschemavalidator_.md): Validating that your Java code matches the schema blueprints.
*   [Chapter 8: TransformationTarget](08_transformationtarget_.md): Defining rules to automatically transform data from one schema format to another.

Now, let's put these pieces together to actually *process* some data using our schemas and transformations.

Imagine your application receives an incoming message or data payload. This data conforms to a specific source schema (like our `UserEventV1` from the last chapter). Based on the defined `TransformationTarget`s on that source schema, Leia might need to transform this data into one or more different target schema formats (like `CustomerProfileV1`).

Once these transformed data payloads are created, they represent new "messages" that need to go somewhere – maybe they need to be sent to a Kafka topic, saved to a database, sent via HTTP to another service, or simply logged.

How does Leia orchestrate this entire flow, taking an initial data payload, applying transformations, and handing off the resulting messages to the correct sending mechanisms?

This is the job of the `LeiaMessageProduceClient`!

## What Problem Are We Solving?

Applications often need to process incoming data and produce outgoing data in potentially different formats. This process involves:

1.  Identifying the format (schema) of the incoming data.
2.  Looking up how this incoming data *should* be processed or transformed based on its schema definition.
3.  Performing any necessary transformations to create data that conforms to different schemas.
4.  Taking the resulting data payloads (which now conform to target schemas) and sending them to the appropriate destinations.

Manually writing code for each data type and each potential transformation target, and then wiring it up to different sending mechanisms (like different message queues or API clients) is complex and repetitive.

We need a central component that acts as a dispatcher: it receives source data, figures out what needs to happen based on schema definitions and transformation rules, generates the required output messages, and then delegates the actual *sending* of these messages to separate components.

`LeiaMessageProduceClient` is this central dispatcher, specifically designed for *producing* messages formatted according to Leia schemas.

## Concept: LeiaMessageProduceClient - The Message Dispatcher

Think of the `LeiaMessageProduceClient` as the control center for outgoing messages guided by Leia schemas. When you have data that you want to process according to your defined schema rules, you give it to the `LeiaMessageProduceClient`.

Its primary responsibilities are:

1.  **Receive Source Data:** It takes an incoming data payload, along with its source [`SchemaKey`](01_schemakey___schemadetails_.md), wrapped in a [`MessageRequest`](./leia-models/src/main/java/com/grookage/leia/models/mux/MessageRequest.java) object.
2.  **Determine Output Messages:** It uses the source `SchemaKey` to find the corresponding [`SchemaDetails`](01_schemakey___schemadetails_.md). It then examines the `transformationTargets` defined in that source schema. For each target, it applies the transformation rules (as learned in [Chapter 8](08_transformationtarget_.md)).
3.  **Generate LeiaMessage Objects:** For each successful transformation, it creates a new [`LeiaMessage`](./leia-models/src/main/java/com/grookage/leia/models/mux/LeiaMessage.java) object. A `LeiaMessage` holds the transformed data payload (as a `JsonNode`), the [`SchemaKey`](01_schemakey___schemadetails_.md) of the *target* schema, and any relevant tags. It can also generate a `LeiaMessage` for the *original* source data if requested (`includeSource` flag in `MessageRequest`).
4.  **Dispatch to Processor:** It takes the collection of generated `LeiaMessage`s and hands them off to a [`MessageProcessor`](10_messageprocessor_.md). The `MessageProcessor` is the component responsible for the *actual sending* or handling of the message (e.g., publishing to Kafka, sending over HTTP).

Essentially, you give the `LeiaMessageProduceClient` one input (`MessageRequest`), and it might produce zero, one, or many outputs (`LeiaMessage`s) which are then passed to a `MessageProcessor`.

## Key Inputs and Outputs

*   **Input:** [`MessageRequest`](./leia-models/src/main/java/com/grookage/leia/models/mux/MessageRequest.java)
    *   `schemaKey`: The `SchemaKey` of the original incoming data.
    *   `message`: The original data payload itself (as a `JsonNode`).
    *   `includeSource`: A flag indicating if the original message should also be included in the output list as a `LeiaMessage`.

*   **Output (from `getMessages`):** `Map<SchemaKey, LeiaMessage>`
    *   A map where keys are the `SchemaKey`s of the resulting messages (either the source schema key or a target schema key) and values are the corresponding `LeiaMessage` objects.

*   **Output (from `processMessages`):** `void`
    *   This method generates the `LeiaMessage`s internally and then passes them to the configured `MessageProcessor` for handling. It doesn't return the messages directly but triggers their processing.

*   **Processed by:** [`MessageProcessor`](10_messageprocessor_.md)
    *   An interface implemented by components that know how to send/handle a list of `LeiaMessage`s (e.g., `KafkaMessageProcessor`, `HttpOutboundProcessor`). The `LeiaMessageProduceClient` relies on a `Supplier<MessageProcessor>` provided during its setup.

## Using the LeiaMessageProduceClient

To use the `LeiaMessageProduceClient`, you first need an instance of it. This client requires several dependencies during its setup:

*   Access to schema definitions ([`LeiaClientRefresher`](./leia-client/src/main/java/com/grookage/leia/client/refresher/LeiaClientRefresher.java) which uses the retriever/repository).
*   A way to validate schemas and get associated Java classes ([`LeiaSchemaValidator`](07_leiaschemavalidator_.md)).
*   An `ObjectMapper` (like Jackson) to work with JSON data (`JsonNode`).
*   A `Supplier<MessageProcessor>` that provides the component responsible for sending the final messages.
*   An optional `Supplier<TargetValidator>` to provide custom validation logic for transformation targets (defaults to `DefaultTargetValidator` if not provided).

In a framework like Dropwizard, the `LeiaClientBundle` helps set up the `LeiaMessageProduceClient` along with its dependencies (like the validator and refresher) based on your configuration.

```java
// Example (Simplified - how you might get it in a Dropwizard app using LeiaClientBundle)
// Inside your Application class's run method:
// LeiaClientBundle<YourConfiguration> leiaBundle = new YourLeiaClientBundle(); // Your custom bundle implementation
// environment.addBundle(leiaBundle);
//
// After environment.run(...) starts:
// LeiaMessageProduceClient produceClient = leiaBundle.getProducerClient();
// // Use this produceClient instance...

// For this tutorial, let's assume you have a configured instance:
import com.grookage.leia.client.LeiaMessageProduceClient;
import com.grookage.leia.models.mux.MessageRequest;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.mux.LeiaMessage;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.Map;

// Assume you have an initialized LeiaMessageProduceClient instance
LeiaMessageProduceClient produceClient = // ... get your configured client instance ... ;

// Assume you have the SchemaKey for your source data (e.g., UserEvent v1)
SchemaKey sourceSchemaKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("UserEvent").version("v1").type("JSONSchema").build();

// Assume you have your incoming data payload as a JsonNode
ObjectMapper mapper = new ObjectMapper();
JsonNode sourcePayload = mapper.createObjectNode() // Example dummy JSON
    .put("userId", "user123")
    .put("eventName", "LoggedIn")
    .put("eventTimestamp", 1678886400000L)
    .putObject("userDetails")
        .put("email", "user@example.com")
        .put("name", "Alice Wonderland")
        .put("age", 30);


// Create the MessageRequest
MessageRequest messageRequest = MessageRequest.builder()
    .schemaKey(sourceSchemaKey) // Identify the source schema
    .message(sourcePayload)     // Provide the source data
    .includeSource(true)        // Also include the original message in the output
    .build();

System.out.println("Created MessageRequest for source schema: " + sourceSchemaKey.getReferenceId());
```

Now you have the `messageRequest` ready. You can either get the resulting `LeiaMessage` objects directly using `getMessages` or trigger their processing using `processMessages`.

Using `getMessages` allows you to inspect the output messages before they are sent:

```java
import com.grookage.leia.client.LeiaMessageProduceClient;
import com.grookage.leia.models.mux.MessageRequest;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.mux.LeiaMessage;
import java.util.Map;

// Assume produceClient and messageRequest are initialized as above

// Get the map of resulting LeiaMessages
// You can optionally pass a TargetValidator here if needed, otherwise it uses the configured one
Map<SchemaKey, LeiaMessage> outputMessages = produceClient.getMessages(messageRequest, null);

System.out.println("Generated " + outputMessages.size() + " output messages.");

// Iterate and inspect the resulting messages
outputMessages.forEach((key, message) -> {
    System.out.println("---");
    System.out.println("Message for Schema: " + key.getReferenceId());
    System.out.println("Tags: " + message.getTags());
    System.out.println("Payload: " + message.getMessage().toPrettyString());
});
```

This call to `getMessages` internally fetches the source schema, finds transformation targets, applies transformations, and returns the map of results. If `includeSource` was true in the `MessageRequest`, one entry in the map will have the source `SchemaKey` and the original payload. Other entries will have the target `SchemaKey`s and the transformed payloads, for each transformation target whose criteria was met.

More commonly, you will use `processMessages`, which performs the same steps as `getMessages` but then automatically passes the resulting `LeiaMessage`s to the `MessageProcessor` configured in the client:

```java
import com.grookage.leia.client.LeiaMessageProduceClient;
import com.grookage.leia.models.mux.MessageRequest;
// Assume produceClient and messageRequest are initialized as above

System.out.println("Processing messages...");

// Process the messages - this triggers transformation and sends to MessageProcessor
// You can optionally pass a MessageProcessor and/or TargetValidator here if needed
produceClient.processMessages(messageRequest, null, null);

System.out.println("Message processing initiated (sent to MessageProcessor).");
// The MessageProcessor will now take the resulting LeiaMessages and handle them (e.g., send to Kafka)
```

The `processMessages` method is the typical entry point for handling incoming data that needs to be processed and potentially routed based on schemas. It encapsulates the transformation logic and decouples it from the final message delivery.

## How LeiaMessageProduceClient Works Internally (Simplified)

The `LeiaMessageProduceClient` orchestrates the process by leveraging other Leia components and utility classes.

Here's a simplified step-by-step walkthrough of what happens when you call `processMessages(messageRequest, ...)`:

1.  **Get Source Schema:** The client extracts the source `SchemaKey` from the `MessageRequest` and uses the schema fetching mechanism (ultimately relying on the `LeiaClientRefresher` which uses the [`SchemaRetriever`](05_schemaretrieval_.md) and [`SchemaRepository`](04_schemarepository_.md)) to retrieve the source `SchemaDetails`. If the schema is not found or is invalid, an error is typically logged or thrown.
2.  **Include Source (if requested):** If the `includeSource` flag is set in the `MessageRequest`, a `LeiaMessage` object is created containing the original source payload and source `SchemaKey`, and added to a temporary list of resulting messages.
3.  **Check Transformation Targets:** It retrieves the set of `transformationTargets` from the source `SchemaDetails`.
4.  **Iterate and Transform:** It loops through each `TransformationTarget` in the set. For each target:
    *   **Validate Target:** It checks if this particular transformation target should be applied. This involves evaluating the optional `criteria` expression from the `TransformationTarget` against the source `message` payload. This logic is delegated to a [`TargetValidator`](./leia-mux/src/main/java/com/grookage/leia/mux/targetvalidator/TargetValidator.java) (either the default one or a custom one provided during client setup or in the `processMessages` call). If the target is not valid according to the criteria, it is skipped.
    *   **Perform Transformation:** If the target is valid, the client performs the data transformation. It delegates this to a utility (`MessageTransformerUtils`). This utility uses the list of `AttributeTransformer`s within the `TransformationTarget`, applying their `transformationPath` (JSONPath) to the source `message` (parsed as a `JsonNode`) to extract values. It then constructs a new `JsonNode` payload for the target schema, mapping the extracted values according to the `attributeName`s. Efficiently, it caches compiled JSONPath expressions (`compiledPaths` map) to avoid recompiling them for every message.
    *   **Validate Target Payload (against Java Class):** After creating the target `JsonNode` payload, Leia performs an optional validation step. It uses the [`LeiaSchemaValidator`](07_leiaschemavalidator_.md) (specifically its `getKlass` method) to get the Java `Class<?>` associated with the *target* schema's `SchemaKey`. It then uses the `ObjectMapper` to attempt to convert the *newly created target `JsonNode` payload* into an instance of that Java class. If this conversion fails (e.g., due to type mismatches, missing required fields based on Java object structure), it indicates the transformation was incorrect or incomplete, and the target message might be skipped or an error logged. This provides a strong check that the transformation logic successfully produced data compatible with the target schema's expected structure as defined in code.
    *   **Create LeiaMessage:** If the transformation and validation against the Java class are successful, a `LeiaMessage` object is created with the target `SchemaKey`, the transformed `JsonNode` payload, and any tags from the `TransformationTarget`. This `LeiaMessage` is added to the temporary list of results.
5.  **Pass to MessageProcessor:** Once all transformation targets have been processed, the client takes the final list of resulting `LeiaMessage`s (including the source if requested and all successful targets) and passes this list to the configured `MessageProcessor`'s `processMessages` method.
6.  **MessageProcessor Handles Delivery:** The `MessageProcessor` then takes over, responsible for the actual delivery or handling of each `LeiaMessage` (e.g., serializing the `JsonNode` payload and publishing it to a message queue).

Here is a simplified sequence diagram for the `processMessages` method:

```mermaid
sequenceDiagram
    participant UserApp
    participant LeiaMessageProduceClient
    participant SchemaRetriever
    participant TargetValidator
    participant MessageTransformerUtils
    participant LeiaSchemaValidator
    participant MessageProcessor

    UserApp->>LeiaMessageProduceClient: processMessages(messageRequest)
    LeiaMessageProduceClient->>SchemaRetriever: Get Source SchemaDetails (using sourceKey from messageRequest)
    SchemaRetriever-->>LeiaMessageProduceClient: Return Source SchemaDetails
    Note over LeiaMessageProduceClient: Add source message if includeSource=true

    LeiaMessageProduceClient->>Source SchemaDetails: Get TransformationTargets
    loop For each TransformationTarget target
        LeiaMessageProduceClient->>TargetValidator: validate(target, messageRequest, sourceSchemaDetails)
        TargetValidator-->>LeiaMessageProduceClient: Return boolean (criteria met?)
        alt Criteria Met
            LeiaMessageProduceClient->>LeiaSchemaValidator: getKlass(targetSchemaKey)
            LeiaSchemaValidator-->>LeiaMessageProduceClient: Return Optional<Class>
            LeiaMessageProduceClient->>MessageTransformerUtils: transformMessage(sourcePayload, target, compiledPaths, mapper)
            MessageTransformerUtils-->>LeiaMessageProduceClient: Return targetPayload (JsonNode)
            LeiaMessageProduceClient->>LeiaMessageProduceClient: Convert targetPayload to targetKlass (validates structure)
            LeiaMessageProduceClient->>LeiaMessageProduceClient: Create LeiaMessage for target
            LeiaMessageProduceClient->>LeiaMessageProduceClient: Add LeiaMessage to results list
        end
    end
    LeiaMessageProduceClient->>MessageProcessor: processMessages(list of LeiaMessage)
    MessageProcessor-->>LeiaMessageProduceClient: Processing initiated/completed
    LeiaMessageProduceClient-->>UserApp: Return
```

This diagram shows the flow from receiving the request, fetching the schema, iterating targets, validating targets (criteria), performing transformations, validating transformation output (against Java class), and finally dispatching to the `MessageProcessor`.

Let's look at simplified code snippets from `LeiaMessageProduceClient.java`:

```java
// File: leia-client/src/main/java/com/grookage/leia/client/LeiaMessageProduceClient.java
// ... imports and class definition

// The main entry method to trigger processing
public void processMessages(MessageRequest messageRequest,
                            MessageProcessor messageProcessor, // Optional override processor
                            TargetValidator retriever) {     // Optional override validator
    // Get the processor instance (use override if provided, otherwise use configured supplier)
    final var processor = null != messageProcessor ? messageProcessor : processorSupplier.get();
    if (null == processor) {
        log.error("No message processor hub supplied to process messages, call getMessages instead");
        throw new UnsupportedOperationException("No message processor hub found");
    }

    // Get the list of messages (includes source and transformed)
    final var messages = getMessages(messageRequest, retriever).values().stream().toList();

    // Pass the list to the MessageProcessor for handling
    processor.processMessages(messages);
}

// Method to generate the output messages (used by processMessages or called directly)
public Map<SchemaKey, LeiaMessage> getMessages(MessageRequest messageRequest,
                                               TargetValidator tValidator) { // Optional override validator
    final var messages = new HashMap<SchemaKey, LeiaMessage>();

    // 1. Get source SchemaDetails using the provided source SchemaKey
    final var sourceSchemaDetails = SchemaUtils.getMatchingSchema(super.getSchemaDetails(), messageRequest.getSchemaKey())
            .orElse(null);
    if (null == sourceSchemaDetails) {
        log.error("No schema found for schemaKey {}", messageRequest.getSchemaKey());
        throw new UnsupportedOperationException("No valid schema found for schemaKey " + messageRequest.getSchemaKey().getReferenceId());
    }

    // 2. Include source message if requested
    if (messageRequest.isIncludeSource()) {
        messages.put(messageRequest.getSchemaKey(), LeiaMessage.builder()
                .schemaKey(sourceSchemaDetails.getSchemaKey())
                .message(messageRequest.getMessage()) // Original payload
                .tags(sourceSchemaDetails.getTags()) // Source schema tags
                .build()
        );
    }

    // 3. Get Transformation Targets from the source schema
    final var transformationTargets = sourceSchemaDetails.getTransformationTargets();
    if (null == transformationTargets) {
        // No transformation targets defined, just return the source message (if included)
        return messages;
    }

    // 4. Iterate through transformation targets and create messages
    transformationTargets.forEach(transformationTarget ->
            // Calls createMessage for each target, adds result if present (Optional)
            createMessage(messageRequest, sourceSchemaDetails, transformationTarget, tValidator)
                    .ifPresent(message -> messages.put(message.getSchemaKey(), message)));

    return messages; // Return the map of all generated messages
}

// Helper method to process a single TransformationTarget and create a LeiaMessage
@SneakyThrows
private Optional<LeiaMessage> createMessage(MessageRequest messageRequest,
                                            SchemaDetails sourceSchemaDetails,
                                            TransformationTarget transformationTarget,
                                            TargetValidator tValidator) {
    // 1. Validate target (check criteria, etc.)
    if (!validTarget(messageRequest, sourceSchemaDetails, transformationTarget, tValidator)) {
        return Optional.empty(); // Skip this target if not valid
    }

    // 2. Get the validated Java Class for the TARGET schema
    final var registeredKlass = getSchemaValidator() // Uses the LeiaSchemaValidator
            .getKlass(transformationTarget.getSchemaKey()).orElse(null);
    if (null == registeredKlass) {
        log.warn("No validated class found for target schema: {}", transformationTarget.getSchemaKey().getReferenceId());
        return Optional.empty(); // Cannot transform if target class is unknown/not validated
    }

    // 3. Parse the source message payload using JsonPath config
    final var sourceContext = JsonPath.using(configuration).parse(messageRequest.getMessage());

    // 4. Perform the transformation using MessageTransformerUtils
    // Uses the source context, target definition, compiled paths cache, and mapper
    final var responseObject = MessageTransformerUtils.transformMessage(sourceContext, transformationTarget,
            getJsonPaths(transformationTarget.getSchemaKey()), getMapper());

    // 5. Validate transformed payload by attempting conversion to target Java Class
    // If this fails (e.g., type mismatch), it will throw an exception (caught by @SneakyThrows)
    getMapper().convertValue(responseObject, registeredKlass);

    // 6. If successful, build and return the LeiaMessage for this target
    return Optional.of(
            LeiaMessage.builder()
                    .schemaKey(transformationTarget.getSchemaKey()) // Target schema key
                    .tags(transformationTarget.getTags())         // Tags from transformation target
                    .message(responseObject)                      // The transformed payload
                    .build()
    );
}

// Helper method to get compiled JsonPath expressions for a schema
private Map<String, JsonPath> getJsonPaths(SchemaKey schemaKey) {
     // Accesses the compiledPaths cache, populated during client start()
    return compiledPaths.containsKey(schemaKey) ? compiledPaths.get(schemaKey) : Map.of();
}

// Helper method that delegates target validation to the TargetValidator
public boolean validTarget(MessageRequest messageRequest,
                           SchemaDetails schemaDetails,
                           TransformationTarget transformationTarget,
                           TargetValidator tValidator) {
    final var initiatedValidator = null != targetValidator ? targetValidator.get() : null; // Get configured validator supplier
    final var validator = Objects.requireNonNullElseGet(tValidator, () -> Objects.requireNonNullElse(initiatedValidator, DEFAULT_VALIDATOR)); // Use override, or configured, or default
    return validator.validate(transformationTarget, messageRequest, schemaDetails); // Call validate on the chosen validator
}

@Override
public void start() {
    // Called during application startup
    // Compiles JsonPath expressions for all schemas known by the validator
    compiledPaths.putAll(
            MessageTransformerUtils.getCompiledPaths(super.getSchemaDetails(), this::valid)
    );
}
// ... other methods and fields ...
```

These snippets show how `processMessages` calls `getMessages`, how `getMessages` iterates through targets calling `createMessage`, and how `createMessage` performs the core transformation logic, using `TargetValidator`, `LeiaSchemaValidator`, `MessageTransformerUtils`, and `ObjectMapper`. The `start()` method populates the `compiledPaths` cache for efficiency.

Notice how `getSchemaDetails()` here comes from `AbstractSchemaClient`. This method likely uses the `LeiaClientRefresher` (passed during client setup) to get the cached list of schemas, similar to how the `SchemaRetriever` worked in [Chapter 5](05_schemaretrieval_.md).

Also, the validation step `getMapper().convertValue(responseObject, registeredKlass)` is crucial. It ensures that the `JsonNode` produced by the transformation (`responseObject`) can actually be mapped into the Java class (`registeredKlass`) that Leia uses to represent data for the target schema. This class was previously discovered and validated by the `LeiaSchemaValidator` during application startup ([Chapter 7](07_leiaschemavalidator_.md)). If this conversion fails, it's a strong signal that the transformation rules (`AttributeTransformer`s) did not correctly produce a JSON structure compatible with the target Java class.

## Benefits of Using LeiaMessageProduceClient

*   **Centralization:** Provides a single point of entry for processing outgoing messages based on schemas.
*   **Automation:** Automatically applies configured transformations based on the source schema and data content.
*   **Decoupling:** Separates the transformation/message generation logic from the actual message sending/delivery mechanism (handled by `MessageProcessor`).
*   **Consistency:** Ensures all messages produced via Leia follow the defined schema and transformation rules.
*   **Testability:** You can use `getMessages` to test the output messages without triggering the actual sending process.
*   **Extensibility:** You can plug in different `MessageProcessor` implementations to send messages to various destinations (Kafka, HTTP, etc.).

`LeiaMessageProduceClient` is the core runtime component that ties together the schema definitions, transformation rules, and message delivery mechanisms, enabling robust and flexible data processing pipelines within your application.

## Conclusion

In this chapter, we learned about the `LeiaMessageProduceClient`, the component that acts as the central dispatcher for processing incoming data according to Leia schemas and producing outgoing `LeiaMessage`s.

We saw that:

*   It takes a `MessageRequest` (source data + schema key) as input.
*   It uses the source `SchemaDetails` and its `transformationTargets` to generate one or more `LeiaMessage` outputs.
*   It relies on `TargetValidator` to check if transformation criteria are met and `MessageTransformerUtils` to perform the actual JSON transformation based on `AttributeTransformer` rules and JSONPath.
*   It uses `LeiaSchemaValidator` to get the target schema's associated Java class and validates the transformed payload by attempting to map it to this class using an `ObjectMapper`.
*   It passes the final list of `LeiaMessage`s to a configured `MessageProcessor` for handling.

The `LeiaMessageProduceClient` is where the rubber meets the road – where the abstract schema definitions are used to process and route real data. The final piece of the puzzle is the `MessageProcessor` itself, which takes the `LeiaMessage` objects and sends them to their intended destinations.

Let's move on to [Chapter 10: MessageProcessor](10_messageprocessor_.md) to understand how these messages are finally delivered.