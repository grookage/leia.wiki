Welcome to the final chapter of our Leia tutorial! We've covered a lot of ground, learning how Leia helps you define, store, retrieve, validate, and transform your data structures.

*   We started with the fundamentals of [SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md) and [SchemaAttribute](02_schemaattribute_.md).
*   We saw how to automate schema definition using [SchemaBuilder](03_schemabuilder_.md).
*   We explored storing and retrieving schemas with [SchemaRepository](04_schemarepository_.md) and [SchemaRetriever](05_schemaretrieval_.md).
*   We learned about managing schema lifecycle with [SchemaIngestor](06_schemaingestor_.md) and ensuring consistency with [LeiaSchemaValidator](07_leiaschemavalidator_.md).
*   Most recently, we saw how [TransformationTarget](08_transformationtarget_.md) defines rules for converting data between schemas and how the [LeiaMessageProduceClient](09_leiamessageproduceclient_.md) uses these rules to generate new messages.

In [Chapter 9](09_leiamessageproduceclient_.md), we learned that the `LeiaMessageProduceClient` takes your source data, finds the relevant schema, applies transformations based on `TransformationTarget` definitions, and produces a list of `LeiaMessage` objects. Each `LeiaMessage` is a new message payload formatted according to a *target* schema, identified by its `SchemaKey`.

But the `LeiaMessageProduceClient` doesn't *send* these messages itself. It prepares them, but then it needs to hand them off to something that knows how to actually deliver them to their final destination (like publishing to a Kafka topic, sending an HTTP request, or writing to a file).

How does Leia handle taking these generated `LeiaMessage`s and sending them to potentially different backends, perhaps grouping messages destined for the same place?

This is the core responsibility of the `MessageProcessor`.

## What Problem Are We Solving?

When your application uses the `LeiaMessageProduceClient`, a single incoming message might result in multiple `LeiaMessage` objects, each potentially needing to go to a different destination. For example, a single "User Created" event could be transformed into:

1.  A message for the "customer-profiles" Kafka topic.
2.  A message for the "user-analytics" data store.
3.  A message sent via HTTP POST to a marketing service.

Each of these destinations requires a different technical mechanism for sending. You wouldn't send a message to Kafka the same way you send an HTTP request.

Furthermore, for efficiency, you might want to group messages together that are going to the *same* destination and send them in batches, rather than one by one.

We need a component that can:

1.  Receive a list of `LeiaMessage`s produced by the `LeiaMessageProduceClient`.
2.  For each message, figure out which destination(s) it should go to.
3.  Group the messages by their destination.
4.  Use the appropriate sending mechanism for each destination group.

The `MessageProcessor` solves this problem by acting as the final dispatcher for generated messages.

## Concept: MessageProcessor - The Outgoing Mail Room

Think of the `MessageProcessor` as the "outgoing mail room" or "shipment dispatcher" for your Leia messages.

When the `LeiaMessageProduceClient` finishes packaging all the required outgoing messages (`LeiaMessage` objects), it drops them off at the `MessageProcessor`.

The `MessageProcessor`'s job is then to:

1.  **Inspect Each Package:** Look at each `LeiaMessage`. This involves checking its target `SchemaKey` and its `tags`.
2.  **Determine Destination:** Based on the `SchemaKey` and `tags`, figure out *where* this message needs to go (e.g., "Send this to the 'Kafka User Events' backend"). This is done by a component called a **`BackendNameResolver`**.
3.  **Sort & Group:** Collect all the packages (messages) and group them based on their determined destination backend.
4.  **Find the Right Delivery Tool:** For each group of messages going to the same backend, find the specific tool (`MessageExecutor`) that knows how to deliver packages to *that specific type* of backend (e.g., "For Kafka messages, use the Kafka sender tool"). This is done by a component called a **`MessageExecutorFactory`**.
5.  **Deliver the Packages:** Hand the group of messages to the correct `MessageExecutor` and tell it to `send()` them. The `MessageExecutor` does the actual technical sending. The `MessageProcessor` might do this concurrently for different backends.

So, the `MessageProcessor` orchestrates the final steps: identifying the destination, finding the right sender tool, grouping messages, and triggering the sending via `MessageExecutor`s.

## Key Components within MessageProcessor

The `DefaultMessageProcessor` (the typical implementation) uses a few key helper components:

*   **`LeiaMessage`**: The input. As we saw in [Chapter 9](09_leiamessageproduceClient.md), this object contains the transformed data payload (`JsonNode`), the target `SchemaKey`, and tags (`List<String>`).
*   **`BackendNameResolver`**: An interface (`BackendNameResolver.java`) with one method: `getEligibleBackends(LeiaMessage leiaMessage)`. Given a `LeiaMessage`, it returns a `List<String>` of backend names (e.g., ["kafka_user_events", "s3_analytics"]). The `MessageProcessor` iterates through these backend names. Leia provides implementations like `TagBasedNameResolver` that determine backend names based on the `tags` in the `LeiaMessage`.
*   **`MessageExecutorFactory`**: An interface (`MessageExecutorFactory.java`) with one method: `getExecutor(String backendName)`. Given a backend name (like "kafka_user_events"), it returns an `Optional<MessageExecutor>`. This factory is responsible for knowing which `MessageExecutor` instance corresponds to which backend configuration.
*   **`MessageExecutor`**: An interface (`MessageExecutor.java`) with one method: `send(List<LeiaMessage> messages)`. This is the component that contains the code for *actually sending* a batch of messages to a specific type of destination (e.g., a `KafkaExecutor` would use a Kafka producer client, an `HttpExecutor` would use an HTTP client).

The `DefaultMessageProcessor` ties these together.

## Using the MessageProcessor

You typically don't instantiate or call `MessageProcessor` directly in your day-to-day application code. Instead, you configure your `LeiaMessageProduceClient` ([Chapter 9](09_leiamessageproduceclient_.md)) with a way to get a `MessageProcessor` instance (usually via a `Supplier`).

The `LeiaMessageProduceClient`'s `processMessages` method (as shown in [Chapter 9](09_leiamessageproduceclient_.md)) is responsible for calling the `MessageProcessor`.

```java
// This is NOT where you typically write the call, this happens INSIDE
// LeiaMessageProduceClient.processMessages:

// Assume produceClient has a configured MessageProcessor supplier
// MessageProcessor processor = produceClient.getMessageProcessor(); // Internally gets it from supplier

// Assume produceClient has generated a list of LeiaMessage objects
// List<LeiaMessage> generatedMessages = ... ;

// The client then calls:
// processor.processMessages(generatedMessages);

// Your application code simply calls:
// produceClient.processMessages(messageRequest, null, null); // As shown in Chapter 9
// And the produceClient takes care of calling the MessageProcessor internally.
```

The important part is configuring the `LeiaMessageProduceClient` with the correct `MessageProcessor` instance (or a supplier for it) during your application's setup. The `DefaultMessageProcessor` needs to be configured with the `BackendNameResolver` and `MessageExecutorFactory` it will use.

```java
import com.grookage.leia.mux.DefaultMessageProcessor;
import com.grookage.leia.mux.executor.MessageExecutorFactory;
import com.grookage.leia.mux.resolver.BackendNameResolver;
import java.util.function.Supplier;

// Example (Simplified): Setting up the DefaultMessageProcessor
// You would first need instances of your specific implementations:
BackendNameResolver myBackendResolver = // ... instantiate your BackendNameResolver (e.g., TagBasedNameResolver) ... ;
MessageExecutorFactory myExecutorFactory = // ... instantiate your MessageExecutorFactory (registers KafkaExecutor, HttpExecutor, etc.) ... ;

// Build the DefaultMessageProcessor
DefaultMessageProcessor messageProcessor = DefaultMessageProcessor.builder()
    .name("my-application-processor") // Give it a name
    .processingThresholdMs(5000)     // Max time to wait for concurrent sends (ms)
    .backendNameResolver(myBackendResolver) // Provide the resolver
    .executorFactory(myExecutorFactory)   // Provide the factory
    .build();

// In your application setup (e.g., Dropwizard Bundle):
// Configure the LeiaMessageProduceClient to use this processor:
// leiaClientBundle.setProcessorSupplier(() -> messageProcessor);
```

This example shows the dependencies required to build the `DefaultMessageProcessor`. It needs to know how to resolve backend names (`BackendNameResolver`) and how to get the right sender (`MessageExecutorFactory`) for those names.

## How MessageProcessor Works Internally (Simplified)

Let's look at the `DefaultMessageProcessor.processMessages` method to see its internal flow.

```java
// File: leia-processor/src/main/java/com/grookage/leia/mux/DefaultMessageProcessor.java
public void processMessages(List<LeiaMessage> messages) {
    // 1. Group messages by the executor needed to send them
    final var executorMapping = getExecutorMapping(messages); // Calls the helper method

    if (executorMapping.isEmpty()) {
        log.debug("Haven't found any eligible executors with the set of messages {}", messages);
        return; // Nothing to send
    }

    // 2. Prepare for concurrent sending
    final var futures = CompletableFuture.allOf( // Waits for all sending tasks to complete
            executorMapping.entrySet().stream() // For each group of messages...
                    .map(each -> CompletableFuture.runAsync( // ...run the sending asynchronously...
                            () -> each.getKey().send(each.getValue()))) // ...by calling send on the executor with the message list
                    .toArray(CompletableFuture[]::new)); // Collect futures

    // 3. Wait for all concurrent sends to finish (with a timeout)
    try {
        futures.get(getProcessingThresholdMs(), TimeUnit.MILLISECONDS); // Wait up to the threshold
    } catch (InterruptedException e) {
        // Handle timeout or interruption
        log.error("Couldn't perform the message processor execution. It exceeded the process duration specified : {}",
                getProcessingThresholdMs(), e);
        Thread.currentThread().interrupt();
        throw new IllegalStateException("Couldn't perform the message processor execution. It exceeded the process duration set at " + getProcessingThresholdMs());
    } catch (Exception e) {
        // Handle other exceptions during sending
        log.error("There is an exception while trying to process messages", e);
        throw new IllegalStateException("There is an exception while trying to process messages", e);
    }
}
```

The core logic is the call to `getExecutorMapping(messages)` followed by triggering asynchronous tasks for each executor group.

Let's look at the `getExecutorMapping` helper method:

```java
// File: leia-processor/src/main/java/com/grookage/leia/mux/DefaultMessageProcessor.java
private Map<MessageExecutor, List<LeiaMessage>> getExecutorMapping(List<LeiaMessage> messages) {
    final var executorMapping = new HashMap<MessageExecutor, List<LeiaMessage>>();
    messages.forEach(message -> { // Loop through each message received from the client
        // 1. Use the resolver to get potential backend names for THIS message
        final var backends = backendNameResolver.getEligibleBackends(message);
        if (!validBackends(backends)) {
            // Log error if no backend is resolved for the message
            log.error("No backends found for message with schemaKey {} and tags {}", message.getSchemaKey(), message.getTags());
            throw LeiaException.error(LeiaProcessorErrorCode.BACKENDS_NOT_FOUND);
        }
        backends.forEach(backend -> { // For each potential backend name...
            // 2. Use the factory to get the executor for that backend name
            final var executor = executorFactory.getExecutor(backend).orElse(null);
            if (!validExecutor(executor)) {
                // Log error if the factory doesn't have an executor for this backend name
                log.error("No executor found for backend name {}", backend);
                throw LeiaException.error(LeiaProcessorErrorCode.EXECUTOR_NOT_FOUND);
            }
            // 3. Add the message to the list for this specific executor
            // computeIfAbsent ensures a list exists for the executor
            executorMapping.computeIfAbsent(executor, k -> new ArrayList<>()).add(message);
        });
    });
    return executorMapping; // Return the map: Executor -> List of Messages for that executor
}
```

This method shows how it iterates through each `LeiaMessage`, asks the `backendNameResolver` for backend names, then asks the `executorFactory` for the corresponding `MessageExecutor`s, and finally builds a map that groups all messages by the `MessageExecutor` instance that will send them.

The `MessageProcessor` delegates the actual sending work to the `MessageExecutor.send(List<LeiaMessage> messages)` method. Implementations of `MessageExecutor` contain the specific code for integrating with external systems (Kafka, HTTP, etc.). Because `send` takes a *list* of messages, executors can implement batching for efficiency.

Here is a simple sequence diagram illustrating the `processMessages` flow:

```mermaid
sequenceDiagram
    participant LeiaMessageProduceClient
    participant DefaultMessageProcessor
    participant BackendNameResolver
    participant MessageExecutorFactory
    participant MessageExecutor

    LeiaMessageProduceClient->>DefaultMessageProcessor: processMessages(list of LeiaMessage)
    DefaultMessageProcessor->>DefaultMessageProcessor: Call getExecutorMapping
    loop For each LeiaMessage message in the list
        DefaultMessageProcessor->>BackendNameResolver: getEligibleBackends(message)
        BackendNameResolver-->>DefaultMessageProcessor: Return List<String> (backend names)
        loop For each backend name
            DefaultMessageProcessor->>MessageExecutorFactory: getExecutor(backend name)
            MessageExecutorFactory-->>DefaultMessageProcessor: Return Optional<MessageExecutor>
            opt Executor found
                DefaultMessageProcessor->>DefaultMessageProcessor: Group message by Executor instance
            end
        end
    end
    DefaultMessageProcessor-->>DefaultMessageProcessor: Return Executor to message list map
    DefaultMessageProcessor->>DefaultMessageProcessor: Trigger concurrent send tasks (CompletableFuture)
    loop For each Executor -> List<Message> entry
        DefaultMessageProcessor->>MessageExecutor: send(list of messages)
        MessageExecutor-->>DefaultMessageProcessor: Sending completes
    end
    DefaultMessageProcessor->>DefaultMessageProcessor: Wait for sends to finish (with timeout)
    DefaultMessageProcessor-->>LeiaMessageProduceClient: Processing finished
```

This diagram shows the flow from receiving the list of messages, mapping them to executors using the resolver and factory, grouping them, and finally invoking the `send` method on each unique `MessageExecutor` instance with its corresponding list of messages, potentially concurrently.

## Code Snippets (Simplified)

We've seen the main methods of `DefaultMessageProcessor`. Here are the interfaces it uses:

```java
// File: leia-processor/src/main/java/com/grookage/leia/mux/MessageProcessor.java
// This is the interface implemented by DefaultMessageProcessor
public interface MessageProcessor {
    String getName(); // Identifier for the processor instance
    void processMessages(List<LeiaMessage> messages); // The main entry point
}
```

```java
// File: leia-processor/src/main/java/com/grookage/leia/mux/resolver/BackendNameResolver.java
// Interface for deciding backend names
public interface BackendNameResolver {
    // Takes a message and returns a list of backend names it should go to
    List<String> getEligibleBackends(LeiaMessage leiaMessage);
}
```

```java
// File: leia-processor/src/main/java/com/grookage/leia/mux/executor/MessageExecutor.java
// Interface for components that know how to send messages
public interface MessageExecutor {
    // Sends a list of messages to a specific destination type
    void send(List<LeiaMessage> messages);
}
```

The `MessageExecutorFactory` is the component responsible for providing instances of `MessageExecutor`. While its specific implementation isn't shown in the core snippets provided, it would typically be a class that holds a map from backend names (strings) to `MessageExecutor` instances, configured during application startup.

```java
// (Hypothetical) File: leia-processor/src/main/java/com/grookage/leia/mux/executor/MessageExecutorFactory.java
// (Based on usage in DefaultMessageProcessor)
public interface MessageExecutorFactory {
    // Returns the MessageExecutor for a given backend name, if found
    Optional<MessageExecutor> getExecutor(String backendName);
}
```

Putting it all together, the `MessageProcessor` uses the `BackendNameResolver` and `MessageExecutorFactory` to route `LeiaMessage` objects to the correct `MessageExecutor`s for final delivery.

## Benefits of Using MessageProcessor

*   **Decoupling:** Separates the message processing/transformation logic (`LeiaMessageProduceClient`) from the actual message sending mechanism (`MessageExecutor`).
*   **Flexibility:** Easily add support for new backend destinations by implementing `MessageExecutor` and configuring the `MessageExecutorFactory`.
*   **Routing Logic:** `BackendNameResolver` provides a centralized place to define complex routing rules based on schema keys, tags, or other message attributes.
*   **Efficiency:** Automatically groups messages by executor, allowing `MessageExecutor` implementations to send messages in batches.
*   **Asynchronous Sending:** `DefaultMessageProcessor` can send messages to different backends concurrently.

The `MessageProcessor` is the final link in the chain, ensuring that the valuable `LeiaMessage`s generated by your schema-driven processing are reliably delivered to their intended destinations.

## Conclusion

In this final chapter, we explored the `MessageProcessor`, the component responsible for the actual sending of `LeiaMessage` objects generated by the `LeiaMessageProduceClient`.

We learned that:

*   `MessageProcessor` receives a list of `LeiaMessage`s.
*   It uses a `BackendNameResolver` to determine the destination backend name(s) for each message.
*   It uses a `MessageExecutorFactory` to find the correct `MessageExecutor` instance for each backend name.
*   It groups messages by the `MessageExecutor` that will handle them.
*   It calls the `send()` method on the `MessageExecutor`s, typically asynchronously, to deliver the messages.
*   This provides a flexible and decoupled way to route and send messages to various backend systems.

With the `MessageProcessor`, we complete the core flow of data through Leia: from defining schemas, building definitions, storing and retrieving them, validating code, transforming data based on rules, generating new messages, and finally dispatching those messages for delivery.

This concludes our beginner-friendly tutorial on the core concepts of Leia. We hope you now have a solid foundation for understanding how Leia can help you manage data schemas and build robust data processing pipelines.