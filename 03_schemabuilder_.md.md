Welcome back to the Leia tutorial! In [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md), we learned how Leia uniquely identifies schemas using `SchemaKey` and represents their full definition with `SchemaDetails`. Then, in [Chapter 2: SchemaAttribute](02_schemaattribute_.md), we dove into the `SchemaAttribute`, the building block used *within* `SchemaDetails` to define individual fields and their types, including complex nested structures.

You saw in Chapter 2 how you could manually create `SchemaAttribute` objects – `StringAttribute`, `ObjectAttribute`, `ArrayAttribute`, and so on – and combine them into a `Set` to build the `SchemaDetails`. This works, but imagine you have dozens or even hundreds of data structures, each with many fields and complex nesting. Manually writing all that `new StringAttribute(...)`, `new ObjectAttribute(...)` code would be incredibly tedious and error-prone!

What if you already have Java classes that represent these data structures? Your application likely uses POJOs (Plain Old Java Objects) or records to model your data. These classes already have the field names and types defined. Wouldn't it be great if Leia could just look at your existing Java classes and automatically generate the corresponding `SchemaDetails`?

This is exactly the problem that `SchemaBuilder` solves!

## What Problem Are We Solving?

Manually defining `SchemaDetails` and its `Set<SchemaAttribute>` can be difficult and time-consuming, especially for complex data structures with many fields and nested objects or arrays.

We need a way to automatically create a Leia schema definition based on an existing data structure, typically represented as a Java class. This automation should handle basic types, collections, maps, and nested custom classes, mirroring the structure of the Java object in the generated schema.

`SchemaBuilder` provides this automation. It uses Java Reflection to inspect your annotated classes and generate the `SchemaDetails` (specifically, the `attributes` part) for you.

## Concept: SchemaBuilder - Automating Schema Creation from Java Classes

`SchemaBuilder` is a utility class that takes a Java class definition and, using reflection, analyzes its fields to produce the corresponding `SchemaAttribute` structure. It reads special annotations on the class to get the necessary information for the `SchemaKey` and other parts of the `SchemaDetails`.

Think of `SchemaBuilder` as a translator. You give it a Java class written in "Java data structure language," and it translates it into a `SchemaDetails` object written in "Leia schema definition language."

The core idea is:

1.  You define your data structure as a standard Java class (POJO or record).
2.  You add a special annotation (`@SchemaDefinition`) to this class to provide Leia-specific metadata (like the schema name, version, etc., which form the `SchemaKey`).
3.  You ask `SchemaBuilder` to "build" the schema from this class.
4.  `SchemaBuilder` inspects the class, its fields, their types, and any relevant annotations to automatically create the `Set<SchemaAttribute>` needed for the `SchemaDetails`.

The output of `SchemaBuilder` is typically a `CreateSchemaRequest`, which wraps the generated `SchemaDetails` and the `SchemaKey`, ready to be sent to Leia's schema management system.

## Use Case: Generating Schema from a Simple User Class

Let's revisit our User example. Suppose you have this Java class:

```java
// File: com/example/data/User.java
package com.example.data;

import com.grookage.leia.models.annotations.SchemaDefinition;
import com.grookage.leia.models.schema.SchemaType;
import com.grookage.leia.models.schema.SchemaValidationType;
// Assume Address and other classes are defined elsewhere

import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.Optional; // Example of how optionality might be handled

@SchemaDefinition(
    name = "User",
    namespace = "user_management",
    version = "v1",
    orgId = "my_company",
    tenantId = "default",
    type = "JSONSchema",
    description = "Schema for user profile data built from Java class",
    schemaType = SchemaType.JSON_SCHEMA, // Use JSON_SCHEMA enum
    validation = SchemaValidationType.MATCHING
)
public class User {
    private String username;
    private int age; // Primitive type
    private Boolean isActive; // Boxed type, potentially optional if null allowed
    private Address address; // Custom nested object
    private List<String> phoneNumbers; // Collection
    private Map<String, String> properties; // Map
    private Optional<String> email; // Optional field using Optional<>

    // Getters and Setters (omitted for brevity)
    // Constructor (omitted for brevity)
}

// Assume Address class might look like this:
// public class Address {
//     private String street;
//     private String city;
//     private String zipCode; // Maybe Optional<String>
//     // Getters/Setters
// }
```

This `User` class defines the structure we want our schema to represent. Notice the `@SchemaDefinition` annotation on the class. This is how we provide Leia-specific metadata directly in the code.

Now, how do we use `SchemaBuilder` to generate the schema from this class?

You would simply call a method on the `SchemaBuilder` utility class:

```java
import com.grookage.leia.common.builder.SchemaBuilder;
import com.grookage.leia.models.schema.ingestion.CreateSchemaRequest;
import com.example.data.User; // Your Java class

import java.util.Optional;

// Call the builder
Optional<CreateSchemaRequest> schemaRequestOptional = SchemaBuilder.buildSchemaRequest(User.class);

// Check if build was successful and get the request
if (schemaRequestOptional.isPresent()) {
    CreateSchemaRequest createSchemaRequest = schemaRequestOptional.get();

    // createSchemaRequest now contains the SchemaKey and SchemaDetails
    // automatically generated from the User.class and its @SchemaDefinition!

    // You could now use this request to ingest the schema into Leia
    // (We'll cover ingestion in Chapter 6)
    System.out.println("Successfully built schema request for User.");
    System.out.println("Schema Name: " + createSchemaRequest.getSchemaKey().getSchemaName());
    System.out.println("Number of attributes: " + createSchemaRequest.getAttributes().size());
    // This would likely output 6 attributes for User: username, age, isActive,
    // address, phoneNumbers, properties, email
} else {
    System.out.println("Failed to build schema request. Is the class annotated?");
}
```

This simple call `SchemaBuilder.buildSchemaRequest(User.class)` does all the heavy lifting. It reads the `@SchemaDefinition`, looks at all the fields in `User.class` (`username`, `age`, `address`, etc.), determines their types, and constructs the necessary `SchemaAttribute` objects (`StringAttribute`, `IntegerAttribute`, `ObjectAttribute` for `Address`, `ArrayAttribute` for `List<String>`, `MapAttribute` for `Map<String, String>`). It then assembles these attributes into a `SchemaDetails` (wrapped in a `CreateSchemaRequest`).

The output `createSchemaRequest` object would contain a `SchemaKey` matching the values in `@SchemaDefinition` and a `Set` of `SchemaAttribute`s representing the `User` class structure: a `StringAttribute` for `username`, an `IntegerAttribute` for `age`, a `BooleanAttribute` for `isActive`, an `ObjectAttribute` for `address` (which itself would contain nested attributes for `street`, `city`, `zipCode`), an `ArrayAttribute` for `phoneNumbers` (with a `StringAttribute` element type), a `MapAttribute` for `properties` (with `StringAttribute` key and value types), and likely a `StringAttribute` for `email` (as `Optional<String>` is often treated as an optional `String`).

This dramatically reduces the amount of manual code you need to write to define your schemas in Leia.

## How SchemaBuilder Works Internally

Let's peek under the hood of `SchemaBuilder` to understand how it performs this magic. It primarily uses **Java Reflection**.

1.  **Starts with the Class:** The `buildSchemaRequest` method receives your Java `Class<?>` object (e.g., `User.class`).
2.  **Reads `@SchemaDefinition`:** It checks if the class has the `@SchemaDefinition` annotation. If not, it returns empty. If present, it reads all the values (name, version, orgId, etc.) from the annotation.
3.  **Builds SchemaKey:** It uses the values from `@SchemaDefinition` to construct a `SchemaKey` object.
4.  **Builds CreateSchemaRequest (Partial):** It starts building the `CreateSchemaRequest` and the `SchemaDetails` within it, populating fields like `schemaKey`, `description`, `schemaType`, `validationType`, and `tags` directly from the annotation values.
5.  **Gets All Fields:** It uses `FieldUtils.getAllFields(klass)` (a helper, likely using reflection like `klass.getDeclaredFields()` and traversing superclasses) to get a list of all declared fields in the class.
6.  **Processes Each Field:** For every `Field` object it finds:
    *   It determines the field's type (`field.getAnnotatedType()` and `field.getType()`). This is the crucial step.
    *   It checks for potential optionality or qualifier information associated with the field (using `BuilderUtils.isOptional(field)` and `BuilderUtils.getQualifiers(field)` - these helper methods likely look for specific annotations or patterns like `Optional<T>`).
    *   It calls another internal method (`schemaAttribute`) to convert the field's type into a `SchemaAttribute`.
7.  **Converts Type to SchemaAttribute (`schemaAttribute` methods):** This is the core logic. The `SchemaBuilder` has overloaded `schemaAttribute` methods to handle different scenarios:
    *   **Simple Types (String, Primitives, Enums, Dates):** If the field type is a basic Java class (`String`, `int`, `Integer`, `boolean`, `Boolean`, `enum`, supported Date types), it creates the corresponding simple `SchemaAttribute` (`StringAttribute`, `IntegerAttribute`, `BooleanAttribute`, `EnumAttribute`, `DateAttribute`).
    *   **Arrays:** If the field is a Java array (`String[]`, `int[]`), it creates an `ArrayAttribute` and recursively calls `schemaAttribute` to determine the `elementAttribute` (the schema attribute for the array's component type).
    *   **Collections (List, Set, etc.):** If the field is a `Collection` type (like `List<String>`, `Set<Address>`), it creates an `ArrayAttribute`. It then uses information about the generic type argument (`<String>`, `<Address>`) to determine the `elementAttribute` by recursively calling `schemaAttribute`. This requires handling `ParameterizedType`.
    *   **Maps:** If the field is a `Map` type (`Map<String, Integer>`), it creates a `MapAttribute`. It uses the generic type arguments (`<String>`, `<Integer>`) to determine the `keyAttribute` and `valueAttribute` by recursively calling `schemaAttribute`. This also involves `ParameterizedType` handling.
    *   **Custom Objects (POJOs/Records):** If the field type is another custom Java class (like our `Address` class), it creates an `ObjectAttribute`. **Crucially, it then recursively calls `getSchemaAttributes`** on this *nested* class (`Address.class`) to get *its* fields and convert *them* into a `Set<SchemaAttribute>`. This set becomes the `nestedAttributes` for the `ObjectAttribute`. This is how `SchemaBuilder` handles nested structures automatically!
    *   **Handling Generics (`TypeVariableContext`):** For complex generic types (like a class `MyWrapper<T>` containing a `T` field), the `TypeVariableContext` helps keep track of what `T` means in the current context (e.g., if `MyWrapper<String>` is used, `T` resolves to `String`). This is more advanced but allows the builder to correctly determine types within generics.
8.  **Collects Attributes:** As each field is processed, the resulting `SchemaAttribute` object is added to a `Set`.
9.  **Adds Attributes to Request:** Once all top-level fields of the original class have been processed and converted, the final `Set<SchemaAttribute>` is added to the `CreateSchemaRequest`.
10. **Returns Request:** The completed `CreateSchemaRequest` is returned, containing the fully built `SchemaDetails` definition derived from the Java class structure.

Here's a simplified sequence diagram showing the process for the `User` class with its nested `Address`:

```mermaid
sequenceDiagram
    participant UserApp
    participant SchemaBuilder
    participant UserClass
    participant ReflectionAPI
    participant AddressClass

    UserApp->>SchemaBuilder: buildSchemaRequest(User.class)
    SchemaBuilder->>UserClass: Read @SchemaDefinition
    SchemaBuilder->>SchemaBuilder: Build SchemaKey, partial CreateSchemaRequest
    SchemaBuilder->>ReflectionAPI: Get fields of User.class
    ReflectionAPI-->>SchemaBuilder: Returns fields (username, age, address, ...)
    loop For each field in UserClass
        SchemaBuilder->>SchemaBuilder: Determine field type, optionality, qualifiers
        alt If field is basic type (String, int)
            SchemaBuilder->>SchemaBuilder: Create basic SchemaAttribute
        alt If field is Address class
            SchemaBuilder->>SchemaBuilder: Create ObjectAttribute for Address
            SchemaBuilder->>ReflectionAPI: Get fields of Address.class (street, city, ...)
            ReflectionAPI-->>SchemaBuilder: Returns fields (street, city, ...)
            loop For each field in AddressClass
                SchemaBuilder->>SchemaBuilder: Determine field type (String)
                SchemaBuilder->>SchemaBuilder: Create basic SchemaAttribute (StringAttribute)
            end
            SchemaBuilder->>SchemaBuilder: Add Address fields as nestedAttributes to ObjectAttribute
        alt If field is List<String>
             SchemaBuilder->>SchemaBuilder: Create ArrayAttribute
             SchemaBuilder->>SchemaBuilder: Determine element type (String)
             SchemaBuilder->>SchemaBuilder: Create basic SchemaAttribute (StringAttribute) for element
             SchemaBuilder->>SchemaBuilder: Add StringAttribute as elementAttribute to ArrayAttribute
        end
        SchemaBuilder->>SchemaBuilder: Add created SchemaAttribute to main set
    end
    SchemaBuilder->>SchemaBuilder: Add final attribute set to CreateSchemaRequest
    SchemaBuilder-->>UserApp: Return Optional<CreateSchemaRequest>
```

This diagram illustrates how `SchemaBuilder` inspects the class, iterates through fields, and recursively processes nested custom classes or collection/map elements to build the complete hierarchy of `SchemaAttribute`s.

## Code Walkthrough (Simplified)

Let's look at the key parts of the `SchemaBuilder.java` code snippet.

First, the main entry point:

```java
// File: leia-common/src/main/java/com/grookage/leia/common/builder/SchemaBuilder.java
// ... imports and annotations

@UtilityClass // Makes all methods static, like a helper class
public class SchemaBuilder {

    public Optional<CreateSchemaRequest> buildSchemaRequest(final Class<?> klass) {
        // 1. Check annotation
        if (Objects.isNull(klass) || !klass.isAnnotationPresent(SchemaDefinition.class)) {
            return Optional.empty(); // Cannot build without the annotation
        }
        // 2. Read annotation
        final var schemaDefinition = klass.getAnnotation(SchemaDefinition.class);

        // 3. Build SchemaKey from annotation values
        final var schemaKey = SchemaKey.builder()
                .namespace(schemaDefinition.namespace())
                // ... other key parts from annotation
                .build();

        // 4. Start building the CreateSchemaRequest & SchemaDetails
        return Optional.of(CreateSchemaRequest.builder()
                .schemaKey(schemaKey) // Add the key
                .description(schemaDefinition.description())
                .schemaType(schemaDefinition.schemaType())
                .validationType(schemaDefinition.validation())
                // 5. Call method to get attributes (the core logic)
                .attributes(getSchemaAttributes(klass))
                .tags(Arrays.asList(schemaDefinition.tags()))
                // ... other fields from annotation or default
                .build()
        );
    }
    // ... other methods
}
```

This `buildSchemaRequest` method handles reading the annotation and setting up the `CreateSchemaRequest`. The crucial part is the call to `getSchemaAttributes(klass)`, which does the actual work of analyzing the class structure.

Now, let's look at `getSchemaAttributes`:

```java
// File: leia-common/src/main/java/com/grookage/leia/common/builder/SchemaBuilder.java
// ...
public class SchemaBuilder {
    // ... buildSchemaRequest method ...

    public Set<SchemaAttribute> getSchemaAttributes(final Class<?> klass) {
        // Get all fields from the class
        return FieldUtils.getAllFields(klass)
                .stream() // Use Java streams to process fields
                .map(field -> schemaAttribute(field, new TypeVariableContext())) // Convert each field to a SchemaAttribute
                .collect(Collectors.toSet()); // Collect results into a Set
    }
    // ... other methods
}
```

`getSchemaAttributes` is straightforward. It gets all fields of the class and uses a stream to call `schemaAttribute` on each one, collecting the results into the required `Set<SchemaAttribute>`. The `TypeVariableContext` is initialized here for handling generics.

The magic happens inside the various `schemaAttribute` methods. There are several overloaded versions, but they all aim to convert a field's type (or just a raw type) into the correct `SchemaAttribute` instance. Here's a look at the one that handles simple classes, arrays, and custom objects:

```java
// File: leia-common/src/main/java/com/grookage/leia/common/builder/SchemaBuilder.java
// ...
public class SchemaBuilder {
    // ... getSchemaAttributes, handleParameterizedType, etc. ...

    // Handles converting a Class object to a SchemaAttribute
    private SchemaAttribute schemaAttribute(final Class<?> klass,
                                            final String name,
                                            final Set<QualifierInfo> qualifiers,
                                            final boolean optional) {
        // Check for specific known types first
        if (klass == String.class) {
            return new StringAttribute(name, optional, qualifiers);
        }
        if (klass.isEnum()) {
            return new EnumAttribute(name, optional, qualifiers, BuilderUtils.getEnumValues(klass));
        }
        // Handle primitive types and their boxed counterparts
        if (klass.isPrimitive() || SchemaConstants.BOXED_PRIMITIVES.contains(klass)) {
            return BuilderUtils.buildPrimitiveAttribute(klass, name, qualifiers, optional);
        }
        // Handle Java arrays (e.g., String[])
        if (klass.isArray()) {
            final var componentType = klass.getComponentType();
            return new ArrayAttribute(
                    name, optional, qualifiers,
                    // Recursively call schemaAttribute for the element type
                    schemaAttribute(componentType, ELEMENT, BuilderUtils.getQualifiers(componentType),
                            BuilderUtils.isOptional(componentType))
            );
        }
        // Handle raw Collection or Map types (less common/ideal, but supported)
        if (ClassUtils.isAssignable(klass, Collection.class)) {
             return new ArrayAttribute(name, optional, qualifiers, null); // No specific element type known
        }
        if (ClassUtils.isAssignable(klass, Map.class)) {
            return new MapAttribute(name, optional, qualifiers, null, null); // No specific key/value type known
        }

        // Handle supported Date types
        if (SchemaConstants.SUPPORTED_DATE_CLASSES.contains(klass)) {
            return new DateAttribute(name, optional, qualifiers);
        }

        // *** This is where custom POJOs/Records are handled! ***
        // Assume it's a custom object
        final var schemaAttributes = getSchemaAttributes(klass); // Recursively get attributes of this nested class!
        return new ObjectAttribute(name, optional, qualifiers, schemaAttributes); // Create ObjectAttribute with nested attributes
    }
    // ... other methods
}
```

This method shows how `SchemaBuilder` checks the `Class<?>` type and creates the appropriate `SchemaAttribute`. Notice the recursive call `getSchemaAttributes(klass)` when it determines the type is a custom object (`// Handling custom defined POJO's`). This allows it to build the nested `ObjectAttribute` structure. It also shows how array elements, collection elements, and map keys/values trigger recursive calls back into the `schemaAttribute` logic to determine *their* types.

For parameterized types like `List<String>` or `Map<String, Integer>`, dedicated `handleParameterizedType`, `handleCollection`, and `handleMap` methods (not fully detailed here, but present in the source) use the generic type information to determine the element/key/value types before creating the `ArrayAttribute` or `MapAttribute`.

In summary, `SchemaBuilder` uses reflection to walk the structure of your annotated Java class, mapping Java types and structures (fields, nested classes, collections, maps) to their Leia schema counterparts (`SchemaAttribute` types, `nestedAttributes`, `elementAttribute`, `keyAttribute`, `valueAttribute`), automatically building the complex `SchemaDetails` object for you.

## Benefits of Using SchemaBuilder

*   **Automation:** Eliminates the need to manually write schema definitions in code.
*   **Consistency:** Ensures your schema definition directly reflects your Java data model. Changes to your Java class structure can be easily mirrored in the schema by regenerating it.
*   **Reduced Errors:** Less manual coding means fewer typos and structural mistakes in schema definitions.
*   **Speed:** Quickly generate schemas for new or existing data structures.

While `SchemaBuilder` is incredibly useful, remember it relies entirely on the Java class structure and the `@SchemaDefinition` annotation. Any aspects of your schema definition not representable by the Java class or the annotation (e.g., complex validation rules beyond basic type/optionality) would still need to be added manually to the generated `CreateSchemaRequest` *after* the builder runs, or potentially via custom annotations that your builder could be extended to understand. However, for defining the *structure* (fields, types, nesting, collections, maps), `SchemaBuilder` is a powerful tool.

## Conclusion

In this chapter, we introduced `SchemaBuilder`, a utility that automates the process of creating Leia schema definitions (`SchemaDetails` contained within a `CreateSchemaRequest`) directly from annotated Java classes.

We learned:

*   Manually building `SchemaDetails` with nested `SchemaAttribute`s can be cumbersome.
*   `SchemaBuilder` uses Java Reflection to inspect classes annotated with `@SchemaDefinition`.
*   It reads `@SchemaDefinition` for `SchemaKey` and other `SchemaDetails` metadata.
*   It analyzes class fields, mapping Java types (primitives, objects, collections, maps) to Leia's `SchemaAttribute` types.
*   It handles nested structures and collections/maps by recursively processing contained types.
*   The output is a `CreateSchemaRequest` ready for schema ingestion.

`SchemaBuilder` significantly simplifies the initial creation of schemas when your data model is already defined in Java classes. Once you have this `CreateSchemaRequest` object, what do you do with it? You need to store it so Leia can use it later for validation, transformation, etc.

This leads us to the next crucial concept: how Leia manages and retrieves these schema definitions. Let's move on to [Chapter 4: SchemaRepository](04_schemarepository_.md).
