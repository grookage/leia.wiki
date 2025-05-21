Welcome back! In [Chapter 1: SchemaKey & SchemaDetails](01_schemakey___schemadetails_.md), we learned that `SchemaKey` is the unique ID for a schema blueprint and `SchemaDetails` is the full blueprint itself, holding all the information about a specific data structure definition.

But what *is* inside that blueprint? What defines the actual fields of your data, like the username, age, or address? This is where `SchemaAttribute` comes in.

## What Problem Are We Solving?

Imagine you have the blueprint for a "User". The `SchemaDetails` object represents that entire blueprint. But a blueprint isn't just one solid block; it's made of many individual parts and sections. For a "User", these parts are fields like:

*   `name`
*   `age`
*   `email`
*   `address`
*   `phone_numbers`

Each of these fields needs its own definition within the overall schema blueprint. What kind of data does `name` hold? Is it a simple piece of text? Is `age` a whole number? What about `address` – is that a single field, or does it have sub-fields like `street`, `city`, and `zip_code`? Can a user have multiple `phone_numbers`, meaning it's a list?

We need a way to define each individual field, specifying its name, what type of data it holds, and any other important rules or characteristics. This is the job of `SchemaAttribute`.

`SchemaAttributes` are the individual building blocks that you assemble to create the structure defined by a `SchemaDetails` blueprint.

## Concept: SchemaAttribute - The Definition of a Single Field

Think of `SchemaAttribute` as the specific instructions for *one field* within your data structure blueprint. Each `SchemaAttribute` defines:

1.  **`name`**: What the field is called (e.g., "username", "orderId", "productPrice").
2.  **`type`**: The kind of data this field holds. Is it text (`STRING`), a whole number (`INTEGER`), a true/false value (`BOOLEAN`), a list of things (`ARRAY`), or perhaps a complex structure with its own fields (`OBJECT`)? Leia uses the `DataType` enum for this.
3.  **`optional`**: Is this field required in the data, or can it be missing? If `optional` is `true`, the field doesn't *have* to be present. If `false`, it must be there.
4.  **`qualifiers`**: Special labels or characteristics you want to associate with this field. For example, you might use a qualifier to mark a field as containing Personally Identifiable Information (`PII`) or as being `Encrypted`. This metadata is useful for various data governance and processing tasks. `qualifiers` is a `Set` of `QualifierInfo` objects.

The `SchemaDetails` object (our full blueprint) contains a collection (specifically, a `Set`) of these `SchemaAttribute` building blocks.

Let's look at the basic structure of the `SchemaAttribute` class:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/attributes/SchemaAttribute.java
// ... imports and annotations like @Data, @NoArgsConstructor, @AllArgsConstructor
// @JsonIgnoreProperties, and important @JsonTypeInfo/@JsonSubTypes

public abstract class SchemaAttribute {

    private DataType type; // What kind of data? (STRING, INTEGER, OBJECT, etc.)

    @Pattern(regexp = "[A-Za-z0-9]*", message = "Please check the attribute name format")
    private String name; // The name of the field (e.g., "username")

    private boolean optional; // Is this field required? (true or false)

    private Set<QualifierInfo> qualifiers; // Special labels (PII, Encrypted, etc.)

    // This is an abstract method used for pattern matching on attribute types
    public abstract <T> T accept(SchemaAttributeAcceptor<T> attributeAcceptor);
}
```

Notice the `@JsonTypeInfo` and `@JsonSubTypes` annotations. These are crucial for Leia's internal workings, especially when storing and retrieving schemas as JSON. Since `SchemaAttribute` is an `abstract` class, you can't create a `SchemaAttribute` directly. Instead, you create instances of its specific subclasses based on the `DataType`, like `StringAttribute`, `IntegerAttribute`, `ObjectAttribute`, etc. The annotations tell the JSON library (Jackson) how to figure out which specific type of `SchemaAttribute` object to create when reading a schema definition from JSON, based on the `"type"` field.

The `DataType` enum lists all the basic types Leia supports:

```java
// File: leia-models/src/main/java/com/grookage/leia/models/attributes/DataType.java
// ... imports and annotations
public enum DataType {
    INTEGER(Integer.class),
    STRING(String.class),
    FLOAT(Float.class),
    DOUBLE(Double.class),
    LONG(Long.class),
    SHORT(Short.class),
    BOOLEAN(Boolean.class),
    BYTES(Byte.class),
    CHARACTER(Character.class),
    DATE(Object.class), // Note: DATE often represented as String or Long timestamp
    ARRAY(Collection.class),
    OBJECT(Object.class),
    MAP(Map.class),
    ENUM(Enum.class); // For fields with a predefined set of values

    private final Class<?> assignableClass;
}
```

Each specific type of `SchemaAttribute` (like `StringAttribute`, `IntegerAttribute`, etc.) extends the base `SchemaAttribute` class and sets its `type` accordingly. For simple types, they often don't add much beyond the base class fields, although they *could* add type-specific properties (like minimum/maximum length for a string, or min/max value for an integer, though these aren't present in the minimal Leia model shown).

Here are examples of simple attribute types:

```java
// Example: A StringAttribute
// (Actual class is simple, inherits from SchemaAttribute)
public class StringAttribute extends SchemaAttribute {
    // Constructor calls super(DataType.STRING, name, optional, qualifiers);
    // ... accept method ...
}

// Example: An IntegerAttribute
public class IntegerAttribute extends SchemaAttribute {
     // Constructor calls super(DataType.INTEGER, name, optional, qualifiers);
     // ... accept method ...
}

// Example: A BooleanAttribute
public class BooleanAttribute extends SchemaAttribute {
     // Constructor calls super(DataType.BOOLEAN, name, optional, qualifiers);
     // ... accept method ...
}
```

You would create instances of these classes to define simple fields:

```java
// Defining a username field: name="username", type=STRING, not optional (required)
StringAttribute usernameAttr = new StringAttribute("username", false, null); // null qualifiers for now

// Defining an age field: name="age", type=INTEGER, optional
IntegerAttribute ageAttr = new IntegerAttribute("age", true, null); // null qualifiers for now

// Defining an is_active field: name="is_active", type=BOOLEAN, not optional (required)
BooleanAttribute isActiveAttr = new BooleanAttribute("is_active", false, null); // null qualifiers for now
```

These simple attributes define basic fields within your schema.

## Defining Complex Structures: Objects, Arrays, and Maps

Real-world data often has nested structures. A "User" might have an "address" which itself has a "street", "city", and "zip_code". A "Product" might have a list of "tags". Leia handles this using specific `SchemaAttribute` subclasses for complex types: `ObjectAttribute`, `ArrayAttribute`, and `MapAttribute`.

These complex attribute types are special because they can contain *other* `SchemaAttribute` objects, allowing you to build nested structures.

### ObjectAttribute: Defining Nested Fields

An `ObjectAttribute` represents a field that is itself a structure with defined sub-fields. It's like putting a smaller blueprint *inside* your main blueprint.

```java
// File: leia-models/src/main/java/com/grookage/leia/models/attributes/ObjectAttribute.java
// ... imports and annotations

public class ObjectAttribute extends SchemaAttribute {
    Set<SchemaAttribute> nestedAttributes; // This object has its own set of attributes

    public ObjectAttribute(final String name,
                           final boolean optional,
                           final Set<QualifierInfo> qualifiers,
                           Set<SchemaAttribute> nestedAttributes) {
        super(DataType.OBJECT, name, optional, qualifiers);
        this.nestedAttributes = nestedAttributes; // Set the attributes for this object
    }

    // ... accept method ...
}
```

The `nestedAttributes` field is key here. It holds a `Set` of *other* `SchemaAttribute` objects, defining the fields that belong to this object attribute.

Let's define an "address" field for our User schema that has nested fields:

```java
// Define the fields *inside* the 'address' object
StringAttribute streetAttr = new StringAttribute("street", false, null); // Street is required
StringAttribute cityAttr = new StringAttribute("city", false, null);   // City is required
StringAttribute zipCodeAttr = new StringAttribute("zip_code", true, null); // Zip code is optional

// Create the set of nested attributes for the address object
Set<SchemaAttribute> addressFields = Set.of(streetAttr, cityAttr, zipCodeAttr);

// Define the address field itself: name="address", type=OBJECT, not optional, with nested fields
ObjectAttribute addressAttr = new ObjectAttribute("address", false, null, addressFields);
```

Now `addressAttr` is a single `SchemaAttribute` that, when added to the `SchemaDetails`'s main `attributes` set, defines a required `address` field containing the `street`, `city`, and `zip_code` sub-fields.

```mermaid
graph TD
    A[SchemaDetails: User v1 Blueprint] --> B(attributes Set)
    B --> C(SchemaAttribute: username)
    B --> D(SchemaAttribute: age)
    B --> E(SchemaAttribute: address)
    E --> F[nestedAttributes Set]
    F --> G(SchemaAttribute: street)
    F --> H(SchemaAttribute: city)
    F --> I(SchemaAttribute: zip_code)
```
This diagram shows how the `SchemaDetails` contains the top-level attributes, and the `address` attribute (which is an `ObjectAttribute`) contains its *own* set of nested attributes.

### ArrayAttribute: Defining Lists

An `ArrayAttribute` represents a field that is a list or collection of items. All items in the list must be of the same type, which is defined by the `elementAttribute`.

```java
// File: leia-models/src/main/java/com/grookage/leia/models/attributes/ArrayAttribute.java
// ... imports and annotations

public class ArrayAttribute extends SchemaAttribute {
    private SchemaAttribute elementAttribute; // The type of items in the array

    public ArrayAttribute(final String name,
                          final boolean optional,
                          final Set<QualifierInfo> qualifiers,
                          SchemaAttribute elementAttribute) {
        super(DataType.ARRAY, name, optional, qualifiers);
        this.elementAttribute = elementAttribute; // Define the type of elements
    }

    // ... accept method ...
}
```

The `elementAttribute` field is crucial. It holds *one* `SchemaAttribute` object which defines the structure or type of *each item* expected in the array.

Let's define a `phone_numbers` field which is an array of strings:

```java
// Define the type of element *inside* the 'phone_numbers' array
// Each element is a String, it doesn't have a name or optional/qualifiers *at this level*
// when defining the element type for an array.
SchemaAttribute stringElement = new StringAttribute(null, false, null); // Name is null for element type

// Define the array field itself: name="phone_numbers", type=ARRAY, optional, with string elements
ArrayAttribute phoneNumbersAttr = new ArrayAttribute("phone_numbers", true, null, stringElement);
```

Now `phoneNumbersAttr` defines an optional field named `phone_numbers` that should contain a list where each item in the list is expected to be a string. You could also have an array of objects, or an array of arrays!

```mermaid
graph TD
    A[SchemaDetails: User v1 Blueprint] --> B(attributes Set)
    B --> C(SchemaAttribute: username)
    B --> D(SchemaAttribute: phone_numbers)
    D --> E(elementAttribute: StringAttribute)
```
This diagram shows the `SchemaDetails` containing the `phone_numbers` attribute (an `ArrayAttribute`), which in turn references the `StringAttribute` that defines the type of each element within the array.

### MapAttribute: Defining Key-Value Structures

A `MapAttribute` represents a field that is a key-value map. You can define the expected type for the keys and the expected type for the values.

```java
// File: leia-models/src/main/java/com/grookage/leia/models/attributes/MapAttribute.java
// ... imports and annotations

public class MapAttribute extends SchemaAttribute {

    private SchemaAttribute keyAttribute; // The type of the keys
    private SchemaAttribute valueAttribute; // The type of the values

    public MapAttribute(final String name,
                        final boolean optional,
                        final Set<QualifierInfo> qualifiers,
                        SchemaAttribute keyAttribute,
                        SchemaAttribute valueAttribute) {
        super(DataType.MAP, name, optional, qualifiers);
        // Preconditions.checkArgument(keyAttribute == null || valueAttribute != null); // A check
        this.keyAttribute = keyAttribute; // Define the type of keys
        this.valueAttribute = valueAttribute; // Define the type of values
    }

    // ... accept method ...
}
```

`keyAttribute` defines the type of the map keys, and `valueAttribute` defines the type of the map values. Like with arrays, these attribute definitions don't typically have names or optional/qualifier flags set at this level, as they define the *type* of the map's contents, not a top-level field.

Let's define a `properties` field which is a map where keys are strings and values are also strings:

```java
// Define the type of key and value *inside* the 'properties' map
SchemaAttribute stringKey = new StringAttribute(null, false, null); // Name is null for key type
SchemaAttribute stringValue = new StringAttribute(null, false, null); // Name is null for value type

// Define the map field itself: name="properties", type=MAP, optional, string keys, string values
MapAttribute propertiesAttr = new MapAttribute("properties", true, null, stringKey, stringValue);
```

This `propertiesAttr` defines an optional field named `properties` that expects a map where keys are strings and values are strings.

```mermaid
graph TD
    A[SchemaDetails: Product v1 Blueprint] --> B(attributes Set)
    B --> C(SchemaAttribute: product_id)
    B --> D(SchemaAttribute: properties)
    D --> E(keyAttribute: StringAttribute)
    D --> F(valueAttribute: StringAttribute)
```
This diagram shows a `SchemaDetails` for a Product containing a `properties` attribute (a `MapAttribute`), which references the `StringAttribute` definitions for its keys and values.

## Putting It Together: Building SchemaDetails with Attributes

Now let's combine what we learned in Chapter 1 with `SchemaAttribute`. A `SchemaDetails` object needs a `SchemaKey` and a `Set` of `SchemaAttribute` objects.

Let's build a simplified `SchemaDetails` for our User v1 schema, incorporating the attributes we defined:

```java
import com.grookage.leia.models.schema.SchemaDetails;
import com.grookage.leia.models.schema.SchemaKey;
import com.grookage.leia.models.schema.SchemaType;
import com.grookage.leia.models.schema.engine.SchemaState;
import com.grookage.leia.models.attributes.SchemaAttribute;
import com.grookage.leia.models.attributes.StringAttribute;
import com.grookage.leia.models.attributes.IntegerAttribute;
import com.grookage.leia.models.attributes.BooleanAttribute;
import com.grookage.leia.models.attributes.ObjectAttribute;
import com.grookage.leia.models.attributes.ArrayAttribute;
import com.grookage.leia.models.qualifiers.QualifierInfo; // Assume QualifierInfo is defined

import java.util.Set;
import java.util.HashSet;

// Assume QualifierInfo class exists, e.g., new QualifierInfo("PII", "Personal Data")
QualifierInfo piiQualifier = new QualifierInfo("PII", "Personal Data");
Set<QualifierInfo> piiSet = Set.of(piiQualifier);

// 1. Define simple attributes for the User schema
StringAttribute usernameAttr = new StringAttribute("username", false, null); // Required String
IntegerAttribute ageAttr = new IntegerAttribute("age", true, null); // Optional Integer
BooleanAttribute isActiveAttr = new BooleanAttribute("is_active", false, null); // Required Boolean

// 2. Define nested attributes for the address object
StringAttribute streetAttr = new StringAttribute("street", false, null);
StringAttribute cityAttr = new StringAttribute("city", false, null);
StringAttribute zipCodeAttr = new StringAttribute("zip_code", true, null);
Set<SchemaAttribute> addressFields = Set.of(streetAttr, cityAttr, zipCodeAttr);

// 3. Define the address object attribute
ObjectAttribute addressAttr = new ObjectAttribute("address", false, piiSet, addressFields); // Address object is required, marked as PII

// 4. Define the element type for the phone_numbers array
SchemaAttribute stringElement = new StringAttribute(null, false, null);

// 5. Define the phone_numbers array attribute
ArrayAttribute phoneNumbersAttr = new ArrayAttribute("phone_numbers", true, null, stringElement); // Optional array of Strings

// 6. Create the set of all top-level attributes for the User schema
Set<SchemaAttribute> userAttributes = new HashSet<>();
userAttributes.add(usernameAttr);
userAttributes.add(ageAttr);
userAttributes.add(isActiveAttr);
userAttributes.add(addressAttr); // Add the complex address object
userAttributes.add(phoneNumbersAttr); // Add the complex phone_numbers array

// 7. Define the SchemaKey for User v1
SchemaKey userSchemaKey = SchemaKey.builder()
    .orgId("my_company")
    .tenantId("default")
    .namespace("user_management")
    .schemaName("User")
    .version("v1")
    .type("JSONSchema")
    .build();

// 8. Create the SchemaDetails object
SchemaDetails userSchemaDetails = SchemaDetails.builder()
    .schemaKey(userSchemaKey) // Link the blueprint to its ID card
    .description("Schema for user profile data with nested structures")
    .schemaState(SchemaState.ACTIVE) // Mark it as ready to use
    .schemaType(SchemaType.JSON_SCHEMA)
    .attributes(userAttributes) // Add the set of SchemaAttributes here!
    // .transformationTargets(...) // Covered in Chapter 8
    .build();

// userSchemaDetails now represents the full User v1 schema blueprint,
// defining all its fields and their types, optionality, qualifiers, and nesting.
```

This example shows how you instantiate different `SchemaAttribute` types and assemble them into a `Set` to define the structure of your data. For complex types (`OBJECT`, `ARRAY`, `MAP`), you first define their contained attributes/elements/key-value types before creating the complex attribute itself. Finally, you add these top-level attributes to the `SchemaDetails` object.

## How Leia Uses SchemaAttributes (Simplified)

When Leia works with a `SchemaDetails` object, the `Set<SchemaAttribute> attributes` field is where it finds the definition of the data structure.

*   **Validation:** When validating incoming data against a schema (covered in [Chapter 7: LeiaSchemaValidator](07_leiaschemavalidator_.md)), Leia iterates through the `attributes` set. For each `SchemaAttribute`, it checks the corresponding field in the data:
    *   Does a required field exist? (Checks `optional`)
    *   Does the data field match the expected `DataType`?
    *   If the attribute is an `ObjectAttribute`, Leia recursively validates the `nestedAttributes`.
    *   If the attribute is an `ArrayAttribute`, Leia validates each element in the data array against the `elementAttribute` definition.
    *   If the attribute is a `MapAttribute`, Leia validates the keys against `keyAttribute` and values against `valueAttribute`.
*   **Transformation:** When transforming data from one schema to another (covered in [Chapter 8: TransformationTarget](08_transformationtarget_.md)), Leia uses the `SchemaAttribute` definitions in both the source and target schemas to understand the structure and perform mappings.
*   **Storage:** When saving `SchemaDetails` (covered in [Chapter 4: SchemaRepository](04_schemarepository_.md)), the entire `SchemaDetails` object, including its set of `SchemaAttribute`s (and their nested attributes/elements), is serialized (often to JSON) and stored. The `@JsonTypeInfo` and `@JsonSubTypes` annotations on `SchemaAttribute` ensure that when Leia reads the stored JSON back, it correctly recreates the specific attribute objects (`StringAttribute`, `ObjectAttribute`, etc.).

The `accept` method on `SchemaAttribute` facilitates tasks like validation and transformation. It's part of the Visitor pattern, which allows writing code that can operate on *any* type of `SchemaAttribute` without needing to know the specific type beforehand. When Leia needs to process an attribute (like validate it), it calls `attribute.accept(validator)`, and the specific attribute type (`StringAttribute`, `ObjectAttribute`, etc.) will call the appropriate method on the `validator` object, allowing specialized logic for each type. You don't need to understand the Visitor pattern deeply for this chapter, just know that the `accept` method is a mechanism Leia uses internally to process attributes based on their specific type.

Here's a very simplified sequence diagram showing validation interacting with SchemaAttributes:

```mermaid
sequenceDiagram
    participant LeiaValidator
    participant SchemaDetails
    participant SchemaAttributes

    LeiaValidator->>SchemaDetails: Validate data (data)
    SchemaDetails-->>LeiaValidator: Get attributes set
    LeiaValidator->>SchemaAttributes: Iterate through attributes
    loop For each attribute
        LeiaValidator->>SchemaAttributes: Call attribute.accept(validator)
        SchemaAttributes-->>LeiaValidator: Specific attribute logic runs
        Note over LeiaValidator,SchemaAttributes: Check type, optionality, validate nested if complex
    end
    LeiaValidator-->>SchemaDetails: Validation result
```

This diagram shows the validator accessing the attributes from the `SchemaDetails` and then using the `accept` method to handle each attribute according to its specific type (string, object, array, etc.).

## Conclusion

In this chapter, we dissected the individual components that make up a schema blueprint: the `SchemaAttribute`. We learned that:

*   `SchemaAttribute` defines a single field within a data structure.
*   It specifies the field's `name`, `type` (using `DataType`), whether it's `optional`, and any special `qualifiers`.
*   Specific subclasses like `StringAttribute`, `IntegerAttribute`, `BooleanAttribute` represent simple data types.
*   Complex subclasses like `ObjectAttribute`, `ArrayAttribute`, and `MapAttribute` allow defining nested data structures by containing other `SchemaAttribute` definitions.
*   `SchemaDetails` uses a `Set` of `SchemaAttribute` objects to represent the complete structure of a data type.

`SchemaAttributes` are fundamental for defining the shape and rules of your data within Leia. You'll build these attributes and assemble them when you create or update schemas. But how do you easily *build* complex `SchemaDetails` objects filled with nested attributes without writing lots of repetitive code?

That's where the next concept comes in! Let's move on to [Chapter 3: SchemaBuilder](03_schemabuilder_.md).