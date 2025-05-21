Welcome back to the Leia tutorial! In our previous chapters, we've learned how to define our data structures:

*   In [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md), we understood how `SchemaKey` uniquely identifies a schema and `SchemaDetails` contains the full blueprint.
*   In [Chapter 2: SchemaAttribute](02_schemaattribute_.md), we saw how `SchemaAttribute` defines the individual fields and nested structures within a schema.
*   In [Chapter 3: SchemaBuilder](03_schemabuilder_.md), we learned how to automatically build `SchemaDetails` from Java classes using `SchemaBuilder`.
*   In [Chapter 4: SchemaRepository](04_schemarepository_.md), we explored the `SchemaRepository`, the central place where Leia stores and manages these `SchemaDetails` blueprints persistently, allowing us to save and retrieve them by their unique `SchemaKey`.

Now you know how to create and store your schema definitions. But what happens when your application needs to use these schemas? Maybe you need to validate some incoming data, and you need the correct schema definition to do it. You could go directly to the `SchemaRepository` using `get(SchemaKey)`.

However, what if:

1.  You need to find a schema, but you don't have the *exact* `SchemaKey`? Maybe you only know the schema name and namespace, and you want the latest active version.
2.  You retrieve schemas very frequently? Going to the database (`SchemaRepository`) every single time can be slow and put unnecessary load on your storage backend.

This is where the `SchemaRetriever` comes into play!

## What Problem Are We Solving?

Directly accessing the `SchemaRepository` is great when you have the precise `SchemaKey` and don't mind the potential latency of a database lookup. However, many common use cases involve finding schemas based on broader criteria or require very fast access for high-throughput operations like message processing.

We need a component that can:

1.  **Find schemas** based on partial information or criteria (like namespace, schema name, or state), not just the exact `SchemaKey`.
2.  Provide a **fast way to access** frequently used schemas, reducing the need to constantly query the underlying `SchemaRepository`.

The `SchemaRetriever` is designed to handle these tasks efficiently.

## Concept: SchemaRetriever - The Smart Librarian

Think of `SchemaRetriever` as the intelligent librarian who helps you find the blueprints (`SchemaDetails`) you need.

*   **Finding Schemas:** If you know the exact unique ID of a blueprint (`SchemaKey`), the librarian can fetch it directly from the main library stacks (`SchemaRepository`).
*   **Searching for Schemas:** If you only have some details (like the blueprint's topic or project name), the librarian can search the library catalog (`SearchRequest` criteria) to find all matching blueprints.
*   **Fast Access via Cache:** For the most popular blueprints that are requested all the time, the librarian keeps local copies on their desk or a special "high-demand" shelf (`cache`). This way, when someone asks for one of these popular blueprints, the librarian doesn't have to go all the way to the stacks every time – they can grab a copy instantly from the cache. This makes retrieval much faster.

The `SchemaRetriever` orchestrates fetching schemas, potentially using a **cache** for speed, and leveraging the `SchemaRepository` as the ultimate source of truth.

## Using the SchemaRetriever

You interact with the `SchemaRetriever` to get `SchemaDetails`. It offers methods to retrieve by `SchemaKey` or by a `SearchRequest`.

First, you need an instance of `SchemaRetriever`. It typically requires a way to get a `SchemaRepository` instance and potentially configuration for the cache:

```java
import com.grookage.leia.core.retrieval.SchemaRetriever;
import com.grookage.leia.repository.SchemaRepository;
import com.grookage.leia.repository.config.CacheConfig; // Configuration for the cache

import java.util.function.Supplier; // Standard Java interface for getting something

// Example (Simplified): Creating a SchemaRetriever instance
// In a real app, this would likely be managed by a framework
Supplier<SchemaRepository> repoSupplier = () -> {
    // This supplier lambda provides an instance of your configured repository
    // e.g., new AerospikeRepository(...) or new ElasticRepository(...)
    System.out.println("SchemaRetriever is getting a SchemaRepository instance...");
    // Replace with your actual repository instantiation logic
    return new DummySchemaRepository(); // Using a dummy for example
};

CacheConfig cacheConfig = new CacheConfig();
cacheConfig.setEnabled(true); // Enable the cache
cacheConfig.setRefreshCacheSeconds(300); // Refresh cache every 300 seconds

SchemaRetriever schemaRetriever = SchemaRetriever.builder()
    .repositorySupplier(repoSupplier) // Tell retriever how to get a repository
    .cacheConfig(cacheConfig)       // Provide cache configuration
    .build();

System.out.println("SchemaRetriever initialized.");
```

This shows how you configure the `SchemaRetriever` with a way to access the `SchemaRepository` and set up its cache. The `Supplier<SchemaRepository>` is used so the retriever can get the repository instance when needed, potentially useful in environments where resources are managed externally.

Now, let's use its methods:

### 1. Retrieving by SchemaKey

This is similar to `SchemaRepository.get(SchemaKey)`, but the `SchemaRetriever` can potentially serve the request from its cache first.

```java
import com.grookage.leia.core.retrieval.SchemaRetriever;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.request.LeiaRequestContext; // Optional context for cache control
import com.grookage.leia.models.schema.SchemaDetails;

import java.util.Optional;

// Assume schemaRetriever is already initialized as above
// Assume you have a SchemaKey object for User v1
SchemaKey userKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("User").version("v1").type("JSONSchema").build();

// You can optionally provide a LeiaRequestContext, which can control cache behavior
LeiaRequestContext context = LeiaRequestContext.builder().ignoreCache(false).build(); // Use cache if enabled

Optional<SchemaDetails> userSchemaOptional = schemaRetriever.getSchemaDetails(context, userKey);

if (userSchemaOptional.isPresent()) {
    SchemaDetails userSchema = userSchemaOptional.get();
    System.out.println("Retrieved schema by key: " + userKey.getReferenceId());
    System.out.println("Description: " + userSchema.getDescription());
} else {
    System.out.println("Schema not found for key: " + userKey.getReferenceId());
}

// You could get the same schema again - subsequent calls might hit the cache!
Optional<SchemaDetails> userSchemaAgain = schemaRetriever.getSchemaDetails(context, userKey);
// This second call would likely be faster if the cache is enabled and populated
```

The `getSchemaDetails(LeiaRequestContext context, SchemaKey schemaKey)` method first checks if the cache is enabled and the context allows using the cache. If so, it tries to get the schema from the cache. Only if it's not in the cache (or cache is disabled/ignored) does it delegate the call to the underlying `SchemaRepository`.

### 2. Searching for Schemas

This is the key difference from directly using the `SchemaRepository`. `SchemaRetriever` allows you to search using criteria defined in a `SearchRequest`.

```java
import com.grookage.leia.core.retrieval.SchemaRetriever;
import com.grookage.leia.models.request.SearchRequest; // Defines search criteria
import com.grookage.leia.models.schema.engine.SchemaState; // Enum for schema state
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.request.LeiaRequestContext;

import java.util.List;
import java.util.Set; // Use Set for collections in builder

// Assume schemaRetriever is already initialized
LeiaRequestContext context = LeiaRequestContext.builder().ignoreCache(false).build();

// Create a SearchRequest to find schemas
SearchRequest searchRequest = SearchRequest.builder()
    .namespaces(Set.of("user", "product")) // Search in these namespaces
    .schemaNames(Set.of("User", "Order"))  // Search for these schema names
    .states(Set.of(SchemaState.ACTIVE)) // Only find schemas in ACTIVE state
    // You can add other criteria like orgId, tenantId, versions, tags, etc.
    .build();

// Use the getSchemaDetails method with the SearchRequest
List<SchemaDetails> foundSchemas = schemaRetriever.getSchemaDetails(context, searchRequest);

if (!foundSchemas.isEmpty()) {
    System.out.println("Found " + foundSchemas.size() + " matching schemas:");
    for (SchemaDetails schema : foundSchemas) {
        System.out.println("- " + schema.getSchemaKey().getReferenceId() + " (State: " + schema.getSchemaState() + ")");
    }
} else {
    System.out.println("No schemas found matching the search criteria.");
}
```

The `getSchemaDetails(LeiaRequestContext context, SearchRequest searchRequest)` method handles searching. Again, it first checks the cache status.

*   **If cache is used:** It gets *all* schemas from the cache (which is populated periodically from the repository) and then filters them in memory based on the criteria in the `SearchRequest`.
*   **If cache is ignored or disabled:** It delegates the search request directly to the underlying `SchemaRepository`, which must implement the `getSchemas(SearchRequest)` method to query the database.

This highlights a difference: retrieving by *exact* key can often be served quickly by the cache lookup (especially if the cache is a map like structure), while searching might involve iterating through the entire cache if cache is used, or performing a database query if the cache is bypassed.

## How SchemaRetriever Works Internally (Simplified)

The `SchemaRetriever` coordinates between the user's request, the cache, and the `SchemaRepository`.

Here's a simplified walkthrough:

1.  **Request Arrives:** A call is made to `schemaRetriever.getSchemaDetails(...)` with a `SchemaKey` or `SearchRequest` and a `LeiaRequestContext`.
2.  **Check Cache Status:** The `SchemaRetriever` checks the `LeiaRequestContext` and its own `CacheConfig` to see if the cache should be used for this request.
3.  **Cache Lookup (if by Key and cache enabled):** If retrieving by `SchemaKey`, it checks if the schema is present in the cache's local storage.
    *   If found in cache, the schema is returned immediately.
    *   If not found in cache (or if searching, or cache is disabled/ignored), proceed to the repository.
4.  **Repository Interaction:** It obtains an instance of the `SchemaRepository` using the provided `repositorySupplier`.
    *   If retrieving by `SchemaKey` (and cache failed or bypassed): It calls `schemaRepository.get(schemaKey)`.
    *   If searching by `SearchRequest` (and cache bypassed): It calls `schemaRepository.getSchemas(searchRequest)`.
5.  **Process Repository Result:** The result from the repository is returned.
6.  **Cache Search (if by SearchRequest and cache enabled):** If searching by `SearchRequest` and the cache is used, the retriever gets the full set of schemas from the cache and filters this set in memory according to the search criteria (`match` method).
7.  **Return Result:** The final result (the found `SchemaDetails` or list of `SchemaDetails`) is returned to the caller.

**Cache Population:** How does the cache get the schemas? The provided code snippets reveal the use of `RepositorySupplier` and `RepositoryRefresher`.

*   `RepositorySupplier`: This is a simple class that knows how to get *all* schemas from the `SchemaRepository` by calling `repositorySupplier.get().getSchemas(SearchRequest.builder().build())`. This effectively performs a search with no specific criteria, returning everything.
*   `RepositoryRefresher`: This component (likely part of a separate library, `korg`) is configured with the `RepositorySupplier`. If caching is enabled and periodic refresh is configured, the `RepositoryRefresher` periodically calls the `RepositorySupplier` to fetch *all* schemas from the repository and stores them in a local `SchemaRegistry` object. The `SchemaRetriever` holds a reference to this `refresher` and accesses its `getData()` method to get the latest `SchemaRegistry` when using the cache. The `SchemaRegistry` is essentially the in-memory cache holding all schemas.

Here is a simple sequence diagram illustrating retrieval by key with cache enabled:

```mermaid
sequenceDiagram
    participant UserApp
    participant SchemaRetriever
    participant Cache (SchemaRegistry)
    participant SchemaRepository

    UserApp->>SchemaRetriever: getSchemaDetails(context, schemaKey)
    SchemaRetriever->>SchemaRetriever: Check cache config & context
    SchemaRetriever->>Cache: Lookup schemaKey
    Cache-->>SchemaRetriever: SchemaDetails (if found)
    SchemaRetriever-->>UserApp: Return Optional<SchemaDetails> (cache hit)

    alt Cache Miss or Bypass
        SchemaRetriever->>SchemaRepository: get(schemaKey)
        SchemaRepository-->>SchemaRetriever: Return Optional<SchemaDetails>
        SchemaRetriever-->>UserApp: Return Optional<SchemaDetails>
    end
```

Here is a simple sequence diagram illustrating a search request with cache enabled:

```mermaid
sequenceDiagram
    participant UserApp
    participant SchemaRetriever
    participant Cache (SchemaRegistry)

    UserApp->>SchemaRetriever: getSchemaDetails(context, searchRequest)
    SchemaRetriever->>SchemaRetriever: Check cache config & context
    SchemaRetriever->>Cache: Get all schemas
    Cache-->>SchemaRetriever: Return List of all SchemaDetails
    SchemaRetriever->>SchemaRetriever: Filter schemas based on searchRequest
    SchemaRetriever-->>UserApp: Return List<SchemaDetails>
```
(Note: The periodic cache refresh happens asynchronously in the background and is not shown in these specific request flow diagrams.)

Let's look at simplified code snippets from the provided files:

From `SchemaRetriever.java`:

```java
// File: leia-core/src/main/java/com/grookage/leia/core/retrieval/SchemaRetriever.java
// ... imports and annotations

public class SchemaRetriever {
    private final Supplier<SchemaRepository> repositorySupplier; // How to get the repository
    private final CacheConfig cacheConfig;                       // Cache settings
    private RepositoryRefresher refresher;                       // Manages the cache population

    // Constructor sets up repositorySupplier and cache, starts refresher if cache enabled
    @Builder
    public SchemaRetriever(final Supplier<SchemaRepository> repositorySupplier,
                           final CacheConfig cacheConfig) {
        this.repositorySupplier = repositorySupplier;
        this.cacheConfig = cacheConfig;

        // If cache is enabled, set up and start the background refresher
        if (null != cacheConfig && cacheConfig.isEnabled()) {
            final var supplier = new RepositorySupplier(repositorySupplier); // Supplier to get all schemas
            supplier.start(); // Start the supplier (though NOOP in provided code)
            this.refresher = RepositoryRefresher.builder() // Refresher uses the supplier
                    .supplier(supplier)
                    .refreshTimeInSeconds(cacheConfig.getRefreshCacheSeconds())
                    .periodicRefresh(true)
                    .build();
            refresher.start(); // Start the background refresh process
        }
    }

    // Helper to check if cache should be used for a request
    private boolean useRepositoryCache(final LeiaRequestContext requestContext) {
        return null != requestContext && !requestContext.isIgnoreCache()
                && null != cacheConfig && cacheConfig.isEnabled();
    }

    // Get schema by key - checks cache first, then repository
    public Optional<SchemaDetails> getSchemaDetails(final LeiaRequestContext requestContext,
                                                    final SchemaKey schemaKey) {
        // Check if cache should be used
        if (useRepositoryCache(requestContext)) {
            // Get data from the refresher's cache (SchemaRegistry)
            return this.refresher.getData().getSchemaDetails(schemaKey);
        } else {
            // Bypass cache, go directly to repository
            return repositorySupplier.get().get(schemaKey);
        }
    }

    // Search for schemas - filters cache or uses repository search
    public List<SchemaDetails> getSchemaDetails(final LeiaRequestContext requestContext,
                                                final SearchRequest searchRequest) {
        // Check if cache should be used
        if (useRepositoryCache(requestContext)) {
            // Get ALL schemas from cache, then filter them based on searchRequest
            return refresher.getData().getSchemaDetails().stream()
                    .filter(each -> match(each, searchRequest)) // Filter logic
                    .toList();
        } else {
            // Bypass cache, delegate search to repository
            return repositorySupplier.get().getSchemas(searchRequest);
        }
    }

    // Method used internally to filter schemas from cache based on SearchRequest criteria
    private boolean match(SchemaDetails schemaDetails, SearchRequest searchRequest) {
        final var schemaKey = schemaDetails.getSchemaKey();
        // Check if namespace matches (if namespaces are specified in searchRequest)
        final var namespaceMatch = CollectionUtils.isNullOrEmpty(searchRequest.getNamespaces()) ||
                searchRequest.getNamespaces().contains(schemaKey.getNamespace());
        // Check if schema name matches (if names are specified)
        final var schemaNameMatch = CollectionUtils.isNullOrEmpty(searchRequest.getSchemaNames()) ||
                searchRequest.getSchemaNames().contains(schemaKey.getSchemaName());
        // Check if schema state matches (if states are specified)
        final var schemaStateMatch = CollectionUtils.isNullOrEmpty(searchRequest.getStates()) ||
                searchRequest.getStates().contains(schemaDetails.getSchemaState());
        // Schema matches if all specified criteria match
        return namespaceMatch && schemaNameMatch && schemaStateMatch;
    }
}
```

This code shows the core logic: check `useRepositoryCache`, then either interact with `this.refresher.getData()` (the cache) or `repositorySupplier.get()` (the repository). For searches using the cache, the `match` method performs the in-memory filtering based on the `SearchRequest` criteria.

From `RepositorySupplier.java`:

```java
// File: leia-core/src/main/java/com/grookage/leia/core/retrieval/RepositorySupplier.java
// ... imports

@AllArgsConstructor
public class RepositorySupplier implements KorgSupplier<SchemaRegistry> {

    private final Supplier<SchemaRepository> rSupplier; // How to get the actual repository

    @Override
    public void start() {
        // NOOP in this specific supplier implementation
    }

    @Override
    public void stop() {
        // NOOP in this specific supplier implementation
    }

    // This method is called periodically by the RepositoryRefresher
    @Override
    public SchemaRegistry get() {
        // 1. Get a SchemaRepository instance
        // 2. Call getSchemas with an empty SearchRequest (gets ALL schemas)
        final var schemaDetailsList = rSupplier.get().getSchemas(
                SearchRequest.builder().build() // Empty search request means "get all"
        );
        // 3. Create a new SchemaRegistry (the cache object)
        final var registry = new SchemaRegistry();
        // 4. Add all retrieved schemas to the registry
        schemaDetailsList.forEach(registry::add);
        // 5. Return the populated registry (this becomes the new cache data)
        return registry;
    }
}
```

This `RepositorySupplier` is simple: its `get()` method fetches all schemas from the `SchemaRepository` and puts them into a `SchemaRegistry` object, which is what the `SchemaRetriever` uses as its cache.

From `RepositoryRefresher.java`:

```java
// File: leia-core/src/main/java/com/grookage/leia/core/retrieval/RepositoryRefresher.java
// ... imports

public class RepositoryRefresher extends AbstractKorgRefresher<SchemaRegistry> {

    @Builder // Allows building like RepositoryRefresher.builder()...build()
    protected RepositoryRefresher(final RepositorySupplier supplier, // The supplier providing schema data
                                  final int refreshTimeInSeconds,    // How often to refresh
                                  final boolean periodicRefresh) {   // Whether to refresh periodically
        // Calls the parent class constructor which sets up the background task
        // to call supplier.get() periodically
        super(supplier, refreshTimeInSeconds, periodicRefresh);
    }

    // The parent class AbstractKorgRefresher handles the scheduling
    // and stores the result of supplier.get() in a field that can be accessed
    // via getData()
    // public SchemaRegistry getData() { ... } is provided by the parent class
}
```

This `RepositoryRefresher` is a wrapper around the `RepositorySupplier`. It inherits functionality from `AbstractKorgRefresher` to run `supplier.get()` in a background thread at a specified interval, keeping the `SchemaRegistry` cache object up-to-date.

Together, these components allow `SchemaRetriever` to provide a performant way to access schemas, offering both direct retrieval by key and flexible searching, backed by a periodically refreshed in-memory cache and the persistent `SchemaRepository`.

## Benefits of Using SchemaRetriever

*   **Improved Performance:** The cache significantly speeds up retrieval for frequently accessed schemas.
*   **Reduced Database Load:** Hitting the cache instead of the repository for many reads reduces the load on your storage backend.
*   **Flexible Searching:** Allows finding schemas using criteria beyond the exact `SchemaKey`.
*   **Decoupling:** Provides an abstraction layer between the schema consumers and the raw `SchemaRepository`.

The `SchemaRetriever` is the primary way your application code will interact with stored schema definitions, offering a convenient and efficient interface built on top of the `SchemaRepository`.

## Conclusion

In this chapter, we explored the `SchemaRetriever`, the component responsible for fetching schema definitions from the repository, often using a cache for faster access.

We learned:

*   `SchemaRetriever` allows retrieving schemas by exact `SchemaKey` or by searching using criteria in a `SearchRequest`.
*   It can leverage an in-memory cache (`SchemaRegistry`, populated by `RepositoryRefresher` and `RepositorySupplier`) to provide fast access to schemas.
*   If a schema is not in the cache (or the cache is bypassed), the `SchemaRetriever` fetches it from the underlying `SchemaRepository`.
*   For searches using the cache, it retrieves all cached schemas and filters them in memory.

The `SchemaRetriever` is crucial for applications needing efficient access to schema definitions for tasks like validation and transformation. Now that we know how to define, build, store, and retrieve schemas, the next logical step is to understand how schemas get into the repository in the first place, especially when they are updated or created programmatically.

Let's move on to [Chapter 6: SchemaIngestor](06_schemaingestor_.md), which handles the process of adding and updating schemas in Leia.