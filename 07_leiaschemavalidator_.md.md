Welcome back to the Leia tutorial! We've come a long way in understanding how Leia manages your data structure definitions.

*   In [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md), we learned about the unique ID (`SchemaKey`) and the full blueprint (`SchemaDetails`).
*   [Chapter 2: SchemaAttribute](02_schemaattribute_.md) showed us how individual fields (`SchemaAttribute`) are defined within that blueprint.
*   [Chapter 3: SchemaBuilder](03_schemabuilder_.md) introduced how to automatically create these blueprints from your Java classes.
*   [Chapter 4: SchemaRepository](04_schemarepository_.md) is where these blueprints are stored persistently.
*   [Chapter 5: SchemaRetriever](05_schemaretriever_.md) helps you efficiently find and retrieve stored blueprints, often using a cache.
*   [Chapter 6: SchemaIngestor](06_schemaingestor_.md) is the controlled process for getting new or updated blueprints into the repository.

So now you have a way to define, build, store, and retrieve your schema blueprints. That's great! But schemas are meant to be *used*. One of their primary purposes is to ensure that data or even your application code conforms to the expected structure and rules.

This is where the `LeiaSchemaValidator` comes in – it's the quality control station for your schemas.

## What Problem Are We Solving?

Imagine you have a detailed blueprint for a new car model (`SchemaDetails`). You're building many cars according to this blueprint. How do you ensure that each car (a piece of data) actually matches the blueprint? Does it have all the required parts (`SchemaAttribute`s)? Are the parts the right type (e.g., is the engine an engine, not a steering wheel)?

Similarly, if you have a team of engineers writing code to build these cars (representing data), how do you ensure their code structures (like Java classes) correctly reflect the car blueprint?

Data flows through modern systems in many forms – JSON objects, messages on a queue, database records, or just objects in your application code. You need a reliable way to check if this data (or the code representing it) matches its expected `SchemaDetails`.

*   Is an incoming JSON message structured correctly according to the User schema?
*   Does the Java class you've written to represent a Product actually have all the fields and types specified in the Product schema?

The `LeiaSchemaValidator` is designed to perform these checks.

## Concept: LeiaSchemaValidator - The Quality Control Station

The `LeiaSchemaValidator` is the component responsible for comparing something (a data payload or a Java class) against a `SchemaDetails` blueprint and reporting any differences or violations.

Think of it as a sophisticated scanner that takes your data (or code) and your schema blueprint and tells you, "Yep, it matches!" or "Hold on, there are these specific issues...".

Leia uses validation in two main scenarios:

1.  **Validating a Java Class against a Schema:** This happens typically at application startup. Leia finds Java classes annotated with `@SchemaDefinition` (the same ones used by `SchemaBuilder` in [Chapter 3](03_schemabuilder_.md)) and checks if their structure (field names, types, nesting, collections) matches the corresponding `SchemaDetails` retrieved from the `SchemaRepository`. This ensures your code is consistent with the schema definition Leia is using. This is handled by `StaticSchemaValidator`.
2.  **Validating a Data Payload (like JSON) against a Schema:** This happens at runtime, often when processing incoming messages or data. Leia takes a data structure (like a Jackson `JsonNode` representing JSON) and checks if it conforms to the `SchemaDetails`. This is handled by `SchemaPayloadValidator` (which isn't the main focus of the `LeiaSchemaValidator` interface itself, but is a key internal utility).

The `LeiaSchemaValidator` interface focuses primarily on the *class* validation aspect and providing access to the validated classes.

## Using the LeiaSchemaValidator

The primary use case for the `LeiaSchemaValidator` interface is validating your application's Java classes against their defined schemas, usually during application startup.

Leia provides an implementation called `StaticSchemaValidator` for this purpose. "Static" here refers to the fact that it validates the *static* structure of your Java classes at build or startup time, rather than validating dynamic data *payloads* at runtime.

First, you need to initialize the `StaticSchemaValidator`. It needs to know where to find your Java classes (the `packageRoots`) and have a way to get the schema definitions (a `supplier` that provides the list of all `SchemaDetails`).

```java
// Example (Simplified): Initializing StaticSchemaValidator
import com.grookage.leia.validator.StaticSchemaValidator;
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.core.retrieval.SchemaRetriever; // Often used to supply schemas

import java.util.List;
import java.util.Set;
import java.util.function.Supplier;

// Assume you have a SchemaRetriever instance configured (as in Chapter 5)
SchemaRetriever schemaRetriever = // ... your configured retriever ... ;

// Create a supplier that gets ALL schemas from the retriever (cache or repo)
Supplier<List<SchemaDetails>> allSchemasSupplier = () -> {
    System.out.println("Validator is getting all schemas...");
    return schemaRetriever.getSchemaDetails(
        // Use a context that ignores cache refresh if needed, or just default context
        com.grookage.leia.models.request.LeiaRequestContext.builder().build(),
        com.grookage.leia.models.request.SearchRequest.builder().build() // Empty search request = get all
    );
};

// Define the root packages where your @SchemaDefinition classes live
Set<String> schemaPackageRoots = Set.of("com.example.data", "com.mycompany.models");

// Build the StaticSchemaValidator
StaticSchemaValidator schemaValidator = StaticSchemaValidator.builder()
    .supplier(allSchemasSupplier) // Provide the supplier for schemas
    .packageRoots(schemaPackageRoots) // Tell it where to find your classes
    .build();

System.out.println("StaticSchemaValidator built.");
```

Once configured, you typically call the `start()` method on the `StaticSchemaValidator`. This is the method that triggers the actual validation process during application initialization.

```java
import com.grookage.leia.validator.StaticSchemaValidator;
// Assume schemaValidator is initialized as above

try {
    System.out.println("Starting schema validation...");
    schemaValidator.start(); // This performs the validation
    System.out.println("Schema validation completed successfully.");

    // If validation fails (in STRICT mode), the start() method will throw an exception,
    // preventing your application from starting with inconsistent schemas.

} catch (com.grookage.leia.common.exception.SchemaValidationException e) {
    System.err.println("Schema validation failed at startup: " + e.getMessage());
    // Handle the error - often means the app cannot proceed
    // System.exit(1); // Or similar application halt
}
```

The `start()` method does the heavy lifting. It finds all your `@SchemaDefinition` annotated classes within the specified `packageRoots`, retrieves the corresponding `SchemaDetails` for each class from the supplier, and then compares the structure of the class against the schema blueprint.

If the validation type specified in the `SchemaDetails` (or its default) is `STRICT`, and any inconsistency is found (missing fields, extra fields, type mismatches), `start()` will throw a `SchemaValidationException`, preventing the application from starting with a mismatch between code and schema. If the validation type is `MATCHING`, it might just log warnings or collect violations without necessarily halting startup, depending on configuration (though the provided code snippet for `StaticSchemaValidator` suggests it throws an exception if *any* violations are found in `start`).

After `start()` has completed successfully, the `StaticSchemaValidator` has internally stored which schema keys correspond to which validated Java classes and whether each of those class-schema pairs was considered valid. You can then use its other methods:

*   `boolean valid(SchemaKey schemaKey)`: Check if the Java class corresponding to the given `SchemaKey` passed the validation during startup.
*   `Optional<Class<?>> getKlass(SchemaKey schemaKey)`: Get the actual Java `Class<?>` object that was found and validated for the given `SchemaKey`.

```java
import com.grookage.leia.validator.StaticSchemaValidator;
import com.grookage.leia.models.schema.SchemaKey;
import java.util.Optional;

// Assume schemaValidator has been successfully started
SchemaKey userKey = SchemaKey.builder()
    .orgId("my_company").tenantId("default").namespace("user").schemaName("User").version("v1").type("JSONSchema").build();

// Check if the User v1 class matched its schema
boolean isValid = schemaValidator.valid(userKey);
System.out.println("User v1 schema validation status: " + isValid);

// Get the validated Java class for User v1
Optional<Class<?>> userClassOptional = schemaValidator.getKlass(userKey);

if (userClassOptional.isPresent()) {
    Class<?> userClass = userClassOptional.get();
    System.out.println("Found validated class for User v1: " + userClass.getName());
} else {
    System.out.println("No validated class found for User v1 key.");
}
```

These methods provide access to the results of the validation performed during the `start()` phase.

## How LeiaSchemaValidator Works Internally (Simplified)

The `StaticSchemaValidator` implementation coordinates several actions:

1.  **Schema Retrieval:** It uses the provided `Supplier<List<SchemaDetails>>` to get all known schema definitions. This supplier typically gets the schemas from the `SchemaRetriever` ([Chapter 5](05_schemaretriever_.md)).
2.  **Class Discovery:** It uses a reflection library (`Reflections`) to scan the configured `packageRoots` and find all Java classes annotated with `@SchemaDefinition`.
3.  **Key Extraction:** For each annotated class, it reads the `@SchemaDefinition` annotation to build the corresponding `SchemaKey` ([Chapter 1](01_schemakey___schemadetails_.md)).
4.  **Schema Matching:** For each found class and its `SchemaKey`, it finds the matching `SchemaDetails` from the list obtained in step 1. Leia has utilities ([`SchemaUtils.getMatchingSchema`](./leia-models/src/main/java/com/grookage/leia/models/utils/SchemaUtils.java)) to find the best matching schema based on the key components, potentially handling wildcard matching.
5.  **Structure Validation (Class vs Schema):** This is the core validation logic, handled by `SchemaValidationUtils`. It compares the fields of the Java class (obtained via reflection) against the `SchemaAttribute`s in the `SchemaDetails`.
    *   It checks that fields in the class correspond to attributes in the schema, respecting the `SchemaValidationType` (`MATCHING` or `STRICT`). `STRICT` means the sets of fields/attributes must match exactly; `MATCHING` means all schema attributes must be present in the class fields (but extra fields in the class are allowed).
    *   For each matching field/attribute pair, it compares the Java type of the field (`field.getType()`, handling generics like `List<String>`, `Map<K, V>`, nested custom classes) against the `DataType` and structure (`ObjectAttribute`, `ArrayAttribute`, `MapAttribute`) of the `SchemaAttribute`.
    *   It recursively validates nested objects, array elements, and map keys/values.
    *   It collects any discrepancies as `LeiaSchemaViolation` objects in a `ViolationContext`.
6.  **Result Storage:** After validating each class against its schema, the `StaticSchemaValidator` stores the validation result (success/failure) and a reference to the Java `Class<?>` object in internal maps (`validationRegistry` and `klassRegistry`), keyed by the `SchemaKey`.
7.  **Startup Check:** If any violations were found during the `start()` process (depending on validation type and configuration), it logs the errors and throws an exception, halting startup.

Here's a simplified sequence diagram for the `start()` method of the `StaticSchemaValidator`:

```mermaid
sequenceDiagram
    participant Application
    participant StaticSchemaValidator
    participant SchemaSupplier
    participant Reflections
    participant SchemaValidationUtils

    Application->>StaticSchemaValidator: start()
    StaticSchemaValidator->>SchemaSupplier: get()
    SchemaSupplier-->>StaticSchemaValidator: Return List<SchemaDetails> (all schemas)
    StaticSchemaValidator->>Reflections: Find classes in packageRoots with @SchemaDefinition
    Reflections-->>StaticSchemaValidator: Return List<Class<?>>
    loop For each annotated Class<?> klass
        StaticSchemaValidator->>klass: Read @SchemaDefinition
        StaticSchemaValidator->>StaticSchemaValidator: Build SchemaKey from annotation
        StaticSchemaValidator->>StaticSchemaValidator: Find matching SchemaDetails from list
        StaticSchemaValidator->>SchemaValidationUtils: valid(schemaDetails, klass)
        Note over SchemaValidationUtils: Compares klass structure to schema attributes recursively
        SchemaValidationUtils-->>StaticSchemaValidator: Return List<LeiaSchemaViolation>
        StaticSchemaValidator->>StaticSchemaValidator: Store validation result and klass (keyed by SchemaKey)
        StaticSchemaValidator->>StaticSchemaValidator: Check for violations
    end
    alt If violations found
        StaticSchemaValidator-->>Application: Throw SchemaValidationException
    end
    alt If no violations
        StaticSchemaValidator-->>Application: Return (successful start)
    end
```

This diagram shows the main steps: getting schemas, finding classes, and then using `SchemaValidationUtils` to perform the crucial comparison for each class/schema pair, storing the outcome.

Let's look at simplified code snippets illustrating key parts:

From `LeiaSchemaValidator.java`:

```java
// File: leia-schema-validator/src/main/java/com/grookage/leia/validator/LeiaSchemaValidator.java
// This is the interface
public interface LeiaSchemaValidator {
    void start(); // Method to trigger validation process
    void stop(); // Lifecycle method
    boolean valid(SchemaKey schemaKey); // Check if a schema key's associated class was valid
    Optional<Class<?>> getKlass(SchemaKey schemaKey); // Get the validated class for a key
}
```
This interface defines the contract for a schema validator. `StaticSchemaValidator` implements this.

From `StaticSchemaValidator.java`:

```java
// File: leia-schema-validator/src/main/java/com/grookage/leia/validator/StaticSchemaValidator.java
// ... imports
@Slf4j
@Builder // Allows StaticSchemaValidator.builder()...build()
public class StaticSchemaValidator implements LeiaSchemaValidator {
    private final Supplier<List<SchemaDetails>> supplier; // Source of schemas
    private final Set<String> packageRoots; // Packages to scan for @SchemaDefinition classes

    private final ConcurrentHashMap<SchemaKey, Boolean> validationRegistry = new ConcurrentHashMap<>(); // Stores validation outcomes
    private final ConcurrentHashMap<SchemaKey, Class<?>> klassRegistry = new ConcurrentHashMap<>(); // Stores validated classes

    // The core validation method for a single class against a schema
    private List<LeiaSchemaViolation> validate(final SchemaKey schemaKey, Class<?> klass) {
        // 1. Get the specific SchemaDetails for this key from the supplier's list
        final var details = com.grookage.leia.models.utils.SchemaUtils.getMatchingSchema(supplier.get(), schemaKey).orElse(null);
        if (null == details) {
            // Handle case where schema is missing in the repository
            throw com.grookage.leia.common.exception.SchemaValidationException.error(
                com.grookage.leia.common.exception.ValidationErrorCode.NO_SCHEMA_FOUND,
                String.format("No schema found with key: %s", schemaKey.getReferenceId()));
        }
        // 2. Use the utility to compare the SchemaDetails structure to the Class<?> structure
        return com.grookage.leia.common.utils.SchemaValidationUtils.valid(details, klass);
    }

    @Override
    public void start() {
        log.info("Starting the schema validator");
        Map<SchemaKey, List<LeiaSchemaViolation>> violations = new HashMap<>();
        // 1. Iterate through configured package roots
        packageRoots.forEach(handlerPackage -> {
            // 2. Use Reflections to find annotated classes
            final var reflections = new Reflections(handlerPackage);
            final var annotatedClasses = reflections.getTypesAnnotatedWith(SchemaDefinition.class);
            // 3. Process each found class
            annotatedClasses.forEach(annotatedClass -> {
                final var annotation = annotatedClass.getAnnotation(SchemaDefinition.class);
                // 4. Build SchemaKey
                final var schemaKey = SchemaKey.builder()
                        .schemaName(annotation.name())
                        // ... build other key parts ...
                        .build();
                // 5. Store class and validate it
                klassRegistry.putIfAbsent(schemaKey, annotatedClass);
                final var schemaViolations = validate(schemaKey, annotatedClass); // Calls the private validate method
                // 6. Store validation result
                validationRegistry.putIfAbsent(schemaKey, schemaViolations.isEmpty());
                if (!schemaViolations.isEmpty()) {
                    violations.putIfAbsent(schemaKey, schemaViolations);
                }
            });
        });
        // 7. Check if any violations were found and potentially throw exception
        if (!violations.isEmpty()) {
            log.error("Found invalid schemas at startup: {}", violations);
            throw com.grookage.leia.common.exception.SchemaValidationException.builder()
                    .errorCode(com.grookage.leia.common.exception.ValidationErrorCode.INVALID_SCHEMAS)
                    .context(Map.of("schemaViolations", violations))
                    .build();
        }
    }

    @Override
    public void stop() { /* ... cleanup logic ... */ }

    // Looks up pre-computed validation result
    @Override
    public boolean valid(SchemaKey schemaKey) {
        return validationRegistry.computeIfAbsent(schemaKey,
                key -> getKlass(key)
                        .map(aClass -> validate(key, aClass).isEmpty()) // Re-validate if not in registry (shouldn't happen after start)
                        .orElse(Boolean.FALSE));
    }

    // Looks up pre-computed class
    @Override
    public Optional<Class<?>> getKlass(SchemaKey schemaKey) {
        return Optional.ofNullable(klassRegistry.get(schemaKey));
    }
}
```

This simplified `StaticSchemaValidator` code shows how it takes the schema supplier and package roots, finds the annotated classes, builds keys, gets schemas, and uses `SchemaValidationUtils.valid` to perform the validation. The results are stored for quick lookup via `valid()` and `getKlass()`.

From `SchemaValidationUtils.java` (responsible for comparing Class vs Schema):

```java
// File: leia-common/src/main/java/com/grookage/leia/common/utils/SchemaValidationUtils.java
// ... imports
@UtilityClass // All methods are static
@Slf4j
public class SchemaValidationUtils {

    // Entry point to validate a Class<?> against SchemaDetails
    public List<LeiaSchemaViolation> valid(final SchemaDetails schemaDetails,
                                           final Class<?> klass) {
        // Calls the core logic with initial context objects
        return valid(schemaDetails.getValidationType(), schemaDetails.getAttributes(), klass,
                new com.grookage.leia.common.violation.ViolationContext(), new com.grookage.leia.common.context.TypeVariableContext());
    }

    // Core recursive validation method
    public List<LeiaSchemaViolation> valid(final SchemaValidationType validationType,
                                           final Set<SchemaAttribute> attributes, // Schema parts to check
                                           final Class<?> klass, // Class part to check
                                           final com.grookage.leia.common.violation.ViolationContext violationContext, // Where to add errors
                                           final com.grookage.leia.common.context.TypeVariableContext typeVariableContext) {
        violationContext.pushClass(klass); // Track current class path
        final var fields = com.grookage.leia.common.utils.FieldUtils.getAllFields(klass); // Get all fields of the class

        // 1. Validate schema structure (missing/extra fields based on ValidationType)
        validateSchemaStructure(validationType, attributes, fields, violationContext);

        // 2. Validate each schema attribute against its corresponding field in the class
        attributes.forEach(eachAttribute -> {
            final var field = com.grookage.leia.common.utils.FieldUtils.filter(eachAttribute.getName(), fields); // Find field by name
            if (field.isEmpty()) {
                // Found attribute in schema but not in class (already checked partially by validateSchemaStructure, but added again for clarity)
                violationContext.addViolation("Missing Field in Class", eachAttribute.getName());
                return;
            }
            // 3. Validate the type and structure of the field against the attribute
            validateField(eachAttribute, field.get(), validationType, violationContext, typeVariableContext);
        });
        violationContext.popClass(); // Pop class from path
        return violationContext.getViolations(); // Return collected errors
    }

    // Helper to validate a single field's type against an attribute's type
    private void validateField(final SchemaAttribute attribute,
                               final java.lang.reflect.Field field, // The Java field
                               final SchemaValidationType validationType,
                               final com.grookage.leia.common.violation.ViolationContext violationContext,
                               final com.grookage.leia.common.context.TypeVariableContext typeVariableContext) {
        final var annotatedType = typeVariableContext.resolveType(field.getAnnotatedType()); // Get field's type info, resolving generics
        validateType(validationType, attribute, annotatedType, violationContext,
                typeVariableContext); // Delegate to type-specific validation
    }

    // Helper that delegates validation based on the Java Type (Class, ParameterizedType, etc.)
    private void validateType(final SchemaValidationType validationType,
                              final SchemaAttribute attribute,
                              final java.lang.reflect.AnnotatedType annotatedType, // Java type information
                              final com.grookage.leia.common.violation.ViolationContext violationContext,
                              final com.grookage.leia.common.context.TypeVariableContext typeVariableContext) {
        final var type = annotatedType.getType();
        if (type instanceof Class<?> klass) {
            validateClass(validationType, attribute, klass, violationContext); // Handle simple classes, arrays (String[], int[]), raw collections/maps, custom objects
        } else if (type instanceof java.lang.reflect.ParameterizedType) {
            validateParameterizedType(validationType, attribute, (java.lang.reflect.AnnotatedParameterizedType)annotatedType, violationContext, typeVariableContext); // Handle generic types (List<String>, Map<K, V>)
        } else if (type instanceof java.lang.reflect.GenericArrayType) {
            validateGenericArrayType(validationType, attribute, (java.lang.reflect.AnnotatedArrayType) annotatedType, violationContext, typeVariableContext); // Handle generic arrays (T[])
        } else {
            violationContext.addViolation("Unsupported class type: " + type);
        }
    }

    // Helper to validate a simple Class<?> against a SchemaAttribute
    private void validateClass(final SchemaValidationType validationType,
                               final SchemaAttribute schemaAttribute,
                               final Class<?> klass, // Java class
                               final com.grookage.leia.common.violation.ViolationContext violationContext) {
        // First, check if the basic Java type matches the expected DataType
        if (!isMatchingType(klass, schemaAttribute)) {
             violationContext.addViolation(String.format("Type mismatch, expected: %s, provided: %s", schemaAttribute.getType(), klass.getSimpleName()),
                     schemaAttribute.getName());
             return; // Stop validation for this attribute if basic type is wrong
        }

        // If it's a complex attribute (Object, Array, Map), perform recursive validation
        schemaAttribute.accept(new com.grookage.leia.models.attributes.SchemaAttributeHandler<Void>(a -> null) {
            @Override // Handle ObjectAttribute
            public Void accept(ObjectAttribute attribute) {
                if (Objects.nonNull(attribute.getNestedAttributes())) {
                     // Recursively validate the nested attributes against the fields of the Java class
                    valid(validationType, attribute.getNestedAttributes(), klass, violationContext, new com.grookage.leia.common.context.TypeVariableContext());
                }
                return null;
            }
            // ... Similar accept methods for ArrayAttribute and MapAttribute to handle raw types or arrays ...
            // (Details omitted for brevity, but they check if the Java type is an Array/Collection/Map and if the schema expects elements/keys/values)
        });
    }

    // Helper to validate ParameterizedType (generics)
    private void validateParameterizedType(final SchemaValidationType validationType,
                                           final SchemaAttribute attribute,
                                           final java.lang.reflect.AnnotatedParameterizedType annotatedParameterizedType, // e.g., List<String>
                                           final com.grookage.leia.common.violation.ViolationContext violationContext,
                                           final com.grookage.leia.common.context.TypeVariableContext typeVariableContext) {
        final var parameterizedType = (java.lang.reflect.ParameterizedType) annotatedParameterizedType.getType();
        final var rawType = (Class<?>) parameterizedType.getRawType(); // e.g., List.class

        if (attribute instanceof ArrayAttribute arrayAttribute) {
             // Check if Java type is Collection and attribute is ArrayAttribute
             if (java.util.Collection.class.isAssignableFrom(rawType)) {
                 // Recursively validate the generic type argument (e.g., 'String' in List<String>)
                 final var elementType = typeVariableContext.resolveType(annotatedParameterizedType.getAnnotatedActualTypeArguments()[0]);
                 validateType(validationType, arrayAttribute.getElementAttribute(), elementType, violationContext, typeVariableContext);
             } else { /* Type mismatch error */ }
        } else if (attribute instanceof MapAttribute mapAttribute) {
             // Check if Java type is Map and attribute is MapAttribute
             if (java.util.Map.class.isAssignableFrom(rawType)) {
                  // Recursively validate key and value type arguments
                 final var keyType = typeVariableContext.resolveType(annotatedParameterizedType.getAnnotatedActualTypeArguments()[0]);
                 final var valueType = typeVariableContext.resolveType(annotatedParameterizedType.getAnnotatedActualTypeArguments()[1]);
                 validateType(validationType, mapAttribute.getKeyAttribute(), keyType, violationContext, typeVariableContext);
                 validateType(validationType, mapAttribute.getValueAttribute(), valueType, violationContext, typeVariableContext);
             } else { /* Type mismatch error */ }
        } else if (attribute instanceof ObjectAttribute objectAttribute) {
            // If schema expects an Object, but Java type is generic custom object (e.g., MyWrapper<T>)
            // Recursively validate the nested attributes against the raw type of the parameterized type
            final var newContext = com.grookage.leia.common.context.TypeVariableContext.from(rawType, annotatedParameterizedType, typeVariableContext);
            valid(validationType, objectAttribute.getNestedAttributes(), rawType, violationContext, newContext);
        } else { /* Type mismatch error */ }
    }

    // Helper to check if a basic Java type matches a SchemaAttribute's expected DataType
    private boolean isMatchingType(final Class<?> klass, final SchemaAttribute attribute) {
        // Uses a Visitor pattern (SchemaAttributeHandler) to check type compatibility for each specific attribute type
        return attribute.accept(new com.grookage.leia.models.attributes.SchemaAttributeHandler<>(
            // Default case: check if the Java class is assignable to the DataType's expected class
            klass -> org.apache.commons.lang3.ClassUtils.isAssignable(klass, attribute.getType().getAssignableClass())) {
                @Override // Special case for ArrayAttribute
                public Boolean accept(ArrayAttribute attribute) {
                     // Accept either Java array or Collection types for ArrayAttribute
                     return klass.isArray() || org.apache.commons.lang3.ClassUtils.isAssignable(klass, java.util.Collection.class);
                }
                @Override // Special case for ObjectAttribute
                public Boolean accept(ObjectAttribute attribute) {
                     // Accept any non-Object.class type as a potential match for ObjectAttribute (simplification)
                     return !klass.equals(Object.class);
                }
                // ... other type-specific checks ...
        });
    }

    // Checks for missing/extra fields based on validation type (STRICT/MATCHING)
    private void validateSchemaStructure(final SchemaValidationType validationType,
                                         final Set<SchemaAttribute> attributes, // Attributes in schema
                                         final List<java.lang.reflect.Field> fields, // Fields in Java class
                                         final com.grookage.leia.common.violation.ViolationContext violationContext) {
        final var fieldNames = fields.stream().map(java.lang.reflect.Field::getName).map(String::toUpperCase).collect(Collectors.toSet());
        final var attributesListed = attributes.stream().map(SchemaAttribute::getName).map(String::toUpperCase).collect(Collectors.toSet());

        validationType.accept(new com.grookage.leia.models.schema.SchemaValidationVisitor<>() {
            @Override // STRICT validation: must match exactly
            public Void strict() {
                final var mismatchedAttributes = com.google.common.collect.Sets.symmetricDifference(fieldNames, attributesListed);
                if (!mismatchedAttributes.isEmpty()) {
                    violationContext.addViolation(String.format("[STRICT] Validation: fields/attributes mismatch :%s", mismatchedAttributes));
                }
                return null;
            }
            @Override // MATCHING validation: all schema attributes must be in class fields
            public Void matching() {
                final var attributesMissing = com.google.common.collect.Sets.difference(attributesListed, fieldNames);
                if (!attributesMissing.isEmpty()) {
                    violationContext.addViolation(String.format("[MATCHING] Validation: Missing attributes in class :%s", attributesMissing));
                }
                return null;
            }
        });
    }
}
```

This `SchemaValidationUtils` code (simplified heavily) shows the recursive nature of validation. `valid()` takes attributes and a class and compares them. `validateField()` gets the type information for a single field. `validateType()` handles different Java Type structures (Class, ParameterizedType). `validateClass()` and `validateParameterizedType()` perform the core comparison and trigger recursion (`valid` calls itself) for complex attributes like `ObjectAttribute` (checking nested attributes against the nested class's fields) or `ArrayAttribute`/`MapAttribute` (checking element/key/value types against the generic type arguments). `isMatchingType` does the basic type compatibility check. `validateSchemaStructure` checks if the *sets* of names match according to the validation type.

From `SchemaPayloadValidator.java` (responsible for comparing JsonNode vs Schema):

```java
// File: leia-common/src/main/java/com/grookage/leia/common/validation/SchemaPayloadValidator.java
// ... imports
@UtilityClass // All methods are static
public class SchemaPayloadValidator {
    // Entry point to validate a JsonNode against SchemaDetails attributes
    public static List<String> validate(final com.fasterxml.jackson.databind.JsonNode jsonNode,
                                        final SchemaValidationType validationType,
                                        final Set<SchemaAttribute> schemaAttributes) {
        final List<String> validationErrors = new ArrayList<>();
        final var schemaMap = schemaAttributes.stream()
                .collect(Collectors.toMap(SchemaAttribute::getName, attribute -> attribute, (a, b) -> b));

        // 1. Validate extra fields (for STRICT validation)
        if (validationType == SchemaValidationType.STRICT) {
            jsonNode.fieldNames().forEachRemaining(fieldName -> {
                if (!schemaMap.containsKey(fieldName)) {
                    validationErrors.add("Unexpected field: " + fieldName);
                }
            });
        }

        // 2. Validate missing and type mismatched fields from schema perspective
        schemaAttributes.forEach(attribute -> {
            final var fieldName = attribute.getName();
             // Check for missing required fields
            if (jsonNode.isObject() && !jsonNode.has(fieldName)) {
                if (!attribute.isOptional()) {
                    validationErrors.add("Missing required field: " + fieldName);
                }
                return; // Skip type validation for missing field
            }
            // Get the JsonNode for the field (handles root node directly or nested fields)
            final var fieldNode = jsonNode.isObject() ? jsonNode.get(fieldName) : jsonNode;

            // 3. Validate the type of the field's JsonNode against the attribute's type
            validateField(fieldNode, attribute, validationType, validationErrors);
        });

        return validationErrors; // Return collected errors
    }

    // Helper to validate a single field's JsonNode against an attribute's type
    private void validateField(final com.fasterxml.jackson.databind.JsonNode fieldNode,
                               final SchemaAttribute attribute,
                               final SchemaValidationType validationType,
                               final List<String> validationErrors) {
        // 1. Check if the JsonNode type matches the SchemaAttribute type
        if (!isMatchingType(fieldNode, attribute)) {
            validationErrors.add("Type mismatch for field: " + attribute.getName() +
                    ". Expected: " + attribute.getType() +
                    ", Found: " + fieldNode.getNodeType());
            return; // Stop validation for this attribute if basic type is wrong
        }

        // 2. If it's a complex attribute (Object, Array, Map), perform recursive validation
        if (attribute instanceof ObjectAttribute objectAttribute) {
            if (objectAttribute.getNestedAttributes() != null) {
                // Recursively validate the fieldNode (which must be an OBJECT node)
                validationErrors.addAll(validate(fieldNode, validationType, objectAttribute.getNestedAttributes()));
            }
        } else if (attribute instanceof ArrayAttribute arrayAttribute) {
            // Recursively validate elements if fieldNode is an ARRAY node
            validateCollectionAttribute(fieldNode, arrayAttribute, validationType, validationErrors);
        } else if (attribute instanceof MapAttribute mapAttribute) {
            // Recursively validate keys/values if fieldNode is an OBJECT node
            validateMapAttribute(fieldNode, mapAttribute, validationType, validationErrors);
        }
    }

    // Helper to check if a JsonNode's type matches a SchemaAttribute's expected type
    private boolean isMatchingType(final com.fasterxml.jackson.databind.JsonNode fieldNode,
                                   final SchemaAttribute attribute) {
        // Uses a Visitor pattern (SchemaAttributeAcceptor) to check type compatibility
        return attribute.accept(new com.grookage.leia.models.attributes.SchemaAttributeAcceptor<>() {
            @Override // Handle BooleanAttribute
            public Boolean accept(BooleanAttribute attribute) { return fieldNode.isBoolean(); }
            // ... other simple type checks (isTextual for String/Enum/Date, isInt/isLong/isDouble for numbers)
            @Override // Handle ArrayAttribute
            public Boolean accept(ArrayAttribute attribute) { return fieldNode.isArray(); }
            @Override // Handle MapAttribute
            public Boolean accept(MapAttribute attribute) { return fieldNode.isObject(); } // JSON objects are used for maps
            @Override // Handle ObjectAttribute
            public Boolean accept(ObjectAttribute attribute) { return fieldNode.isObject(); }
        });
    }
    // ... validateCollectionAttribute and validateMapAttribute helpers ...
}
```

This `SchemaPayloadValidator` code is similar in structure to `SchemaValidationUtils` but operates on `JsonNode` instead of `Class<?>` and `Field`. It checks JSON node types (`isTextual()`, `isObject()`, `isArray()`, etc.) against the expected `DataType` and recursively validates nested JSON structures (`ObjectNode`, `ArrayNode`) against the corresponding `nestedAttributes`, `elementAttribute`, `keyAttribute`, and `valueAttribute`.

While `SchemaPayloadValidator` is distinct from the `LeiaSchemaValidator` interface discussed in this chapter, it's important to know that Leia provides tools for both compile-time (or startup) code validation and runtime data validation using the same core `SchemaDetails` definitions.

## Benefits of Using LeiaSchemaValidator

*   **Code-Schema Consistency:** Ensures your Java classes match the schema definitions that Leia uses, catching structural errors early.
*   **Early Error Detection:** Validation errors at startup prevent applications from running with potentially incompatible data models.
*   **Data Quality:** (Via `SchemaPayloadValidator`) Ensures incoming or processed data conforms to the expected structure and types.
*   **Reduced Runtime Bugs:** Catches issues that might otherwise lead to unexpected errors when processing data.

The `LeiaSchemaValidator` (specifically `StaticSchemaValidator` for class validation) is a critical component for maintaining consistency between your code and your schema definitions, providing confidence that your application is built to handle data according to the established blueprints.

## Conclusion

In this chapter, we explored the `LeiaSchemaValidator`, the component responsible for validating structures against schema definitions.

We focused on `StaticSchemaValidator`, which:

*   Runs typically at application startup.
*   Finds Java classes annotated with `@SchemaDefinition`.
*   Retrieves corresponding `SchemaDetails` from a schema supplier.
*   Uses `SchemaValidationUtils` to compare the structure (fields, types, nesting) of the Java class against the `SchemaAttribute`s in the schema blueprint.
*   Stores validation results and validated classes, accessible via `valid()` and `getKlass()`.
*   Can prevent application startup if schema-code mismatches are found (especially in `STRICT` mode).

We also briefly touched upon `SchemaPayloadValidator`, a related utility for validating data payloads (like `JsonNode`) against schemas at runtime.

With validation in place, you can trust that your data (and the code processing it) aligns with the defined blueprints. But what if you need to change the shape of your data, transforming it from one schema format to another?

That's where the next concept comes in! Let's move on to [Chapter 8: TransformationTarget](08_transformationtarget_.md).