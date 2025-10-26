# FastWeb Content Schema System

Complete guide to defining user-defined types in `.fwc` format.

---

## 1. Introduction

The schema system allows users to extend FastWeb Content with custom types beyond the built-in primitives. Schemas define:

- Custom type names
- Required and optional properties
- Property types and validation
- Nesting rules (what children are allowed)
- Default values
- Documentation

---

## 2. Schema Definition Location

Schemas can be defined in two ways:

### 2.1 Inline Schema

Define types directly in the page file:

```yaml
page:
  types:
    - name: "custom-card"
      properties:
        title:
          type: string
          required: true

  sections:
    - type: custom-card
      title: "My Card"
```

### 2.2 External Schema File

Define types in a separate `.fwc` file and import:

```yaml
# schema/types.fwc
types:
  - name: "custom-card"
    properties:
      title:
        type: string
        required: true
```

```yaml
# page.fwc
page:
  imports:
    - path: "schema/types.fwc"

  sections:
    - type: custom-card
      title: "My Card"
```

### 2.3 Both (Recommended for Large Projects)

```
/content/
  schema/
    base-types.fwc         # Shared types across all pages
    product-types.fwc      # Product-specific types
    marketing-types.fwc    # Marketing-specific types
  pages/
    home.fwc               # Imports base + marketing types
    products.fwc           # Imports base + product types
```

---

## 3. Schema Structure

### 3.1 Root Structure

```yaml
types:
  - name: string                    # Type identifier (required)
    description: string             # Type description (optional)
    extends: string                 # Base type to extend (optional)
    properties: object              # Property definitions (optional)
    children: object                # Child nesting rules (optional)
    css: object                     # CSS configuration (optional)
    examples: array                 # Usage examples (optional)
```

### 3.2 Complete Example

```yaml
types:
  - name: "testimonial-card"
    description: "Customer testimonial with quote, author, and optional rating"

    properties:
      quote:
        type: string
        required: true
        description: "Customer quote text"

      author:
        type: string
        required: true
        description: "Author name"

      role:
        type: string
        required: false
        description: "Author's role or title"

      company:
        type: string
        required: false
        description: "Author's company"

      avatar:
        type: image
        required: false
        description: "Author headshot"

      rating:
        type: number
        required: false
        min: 1
        max: 5
        default: 5
        description: "Star rating (1-5)"

    children:
      allowed: false

    css:
      allowed: true

    examples:
      - quote: "This product changed my workflow!"
        author: "Jane Doe"
        role: "CEO"
        company: "TechCorp"
        rating: 5
```

---

## 4. Property Definitions

### 4.1 Property Schema

```yaml
propertyName:
  type: string                      # Property type (required)
  required: boolean                 # Is required (optional, default: false)
  default: any                      # Default value (optional)
  description: string               # Property description (optional)

  # Type-specific constraints
  min: number                       # Min value (number, string length, array length)
  max: number                       # Max value (number, string length, array length)
  pattern: string                   # Regex pattern (string only)
  enum: array                       # Allowed values (any type)

  # Object/Array types
  items: object                     # Array item schema (array only)
  properties: object                # Nested object properties (object only)
```

### 4.2 Property Types

**Primitive types**:
- `string`
- `number`
- `boolean`
- `null`

**Complex types**:
- `array`
- `object`

**Built-in primitive types** (from PRIMITIVES.md):
- `text`
- `heading`
- `image`
- `video`
- `link`
- `list`
- `table`
- `button`
- `form`
- `input`
- `section`
- `div`
- `span`

**Custom types**:
- Any user-defined type name

### 4.3 Property Examples

#### String Property

```yaml
title:
  type: string
  required: true
  description: "Card title"
  min: 1              # Minimum length
  max: 100            # Maximum length
```

#### String with Enum

```yaml
variant:
  type: string
  required: false
  default: "default"
  enum:
    - "default"
    - "primary"
    - "secondary"
    - "ghost"
  description: "Visual variant"
```

#### String with Pattern

```yaml
email:
  type: string
  required: true
  pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"
  description: "Email address"
```

#### Number Property

```yaml
price:
  type: number
  required: true
  min: 0
  max: 999999.99
  description: "Product price"
```

#### Boolean Property

```yaml
featured:
  type: boolean
  required: false
  default: false
  description: "Is this item featured"
```

#### Array Property (Simple)

```yaml
tags:
  type: array
  required: false
  items:
    type: string
  min: 1              # Minimum array length
  max: 10             # Maximum array length
  description: "Item tags"
```

#### Array Property (Complex)

```yaml
features:
  type: array
  required: true
  items:
    type: object
    properties:
      icon:
        type: image
        required: false
      title:
        type: string
        required: true
      description:
        type: string
        required: true
  min: 1
  description: "Feature list"
```

#### Object Property

```yaml
metadata:
  type: object
  required: false
  properties:
    author:
      type: string
      required: true
    date:
      type: string
      required: true
    category:
      type: string
      required: false
  description: "Post metadata"
```

#### Built-in Primitive Type

```yaml
heading:
  type: heading
  required: true
  description: "Section heading"

image:
  type: image
  required: false
  description: "Hero image"

cta:
  type: button
  required: false
  description: "Call-to-action button"
```

#### Custom Type Reference

```yaml
author:
  type: author-card      # References another custom type
  required: true
  description: "Article author"
```

---

## 5. Children Rules

Define what nested content is allowed inside a custom type.

### 5.1 Children Schema

```yaml
children:
  allowed: boolean                  # Allow any children (optional, default: true)
  types: array                      # Allowed child types (optional)
  min: number                       # Minimum children (optional)
  max: number                       # Maximum children (optional)
  description: string               # Description (optional)
```

### 5.2 Children Examples

#### No Children Allowed

```yaml
children:
  allowed: false
```

Usage:
```yaml
- type: stat-card
  value: "10,000"
  label: "Users"
  # ❌ Cannot add children
```

#### Any Children Allowed

```yaml
children:
  allowed: true
```

Usage:
```yaml
- type: custom-section
  heading:
    text: "Section"
  children:
    - type: text
      content: "Any content"
    - type: image
      src: "/image.jpg"
      alt: "Image"
```

#### Specific Child Types

```yaml
children:
  allowed: true
  types:
    - "feature-card"
    - "testimonial-card"
  min: 1
  max: 6
  description: "Feature or testimonial cards only"
```

Usage:
```yaml
- type: card-grid
  children:
    - type: feature-card
      title: "Feature 1"

    - type: testimonial-card
      quote: "Great!"
      author: "John"

    # ❌ ERROR: type 'text' not allowed
    - type: text
      content: "Invalid"
```

#### Content Property Alternative

Some types may use a `content` property instead of `children`:

```yaml
types:
  - name: "card"
    properties:
      title:
        type: string
        required: true
      content:
        type: array
        required: false
        items:
          type: object  # Any primitive type
        description: "Card body content"
```

Usage:
```yaml
- type: card
  title: "My Card"
  content:
    - type: text
      content: "Card text"
    - type: button
      label: "Action"
```

---

## 6. Type Inheritance

### 6.1 Extends Keyword

Extend existing types to create variations:

```yaml
types:
  # Base type
  - name: "base-card"
    properties:
      title:
        type: string
        required: true
      description:
        type: string
        required: false
    children:
      allowed: false

  # Extended type
  - name: "icon-card"
    extends: "base-card"
    properties:
      icon:
        type: image
        required: true
      # Inherits: title, description
```

### 6.2 Inheritance Rules

1. **Properties are merged**: Child type inherits all parent properties
2. **Child can override**: Child properties override parent with same name
3. **Children rules are merged**: If both define children rules, child takes precedence
4. **CSS rules are merged**: Child inherits CSS settings unless overridden

### 6.3 Extending Built-in Types

```yaml
types:
  - name: "fancy-button"
    extends: "button"
    properties:
      icon:
        type: image
        required: false
      badge:
        type: string
        required: false
      # Inherits: label, href, action, variant, etc.
```

Usage:
```yaml
- type: fancy-button
  label: "Download"
  href: "/download"
  icon:
    src: "/icons/download.svg"
    alt: "Download"
  badge: "New"
```

---

## 7. CSS Configuration

Configure CSS support for custom types.

### 7.1 CSS Schema

```yaml
css:
  allowed: boolean                  # Allow CSS properties (default: true)
  required: boolean                 # Require CSS (default: false)
  properties: array                 # Specific CSS props allowed (optional)
```

### 7.2 CSS Examples

#### CSS Allowed (Default)

```yaml
css:
  allowed: true
```

Usage:
```yaml
- type: custom-card
  css:
    class: "card-shadow"
    id: "main-card"
```

#### CSS Not Allowed

```yaml
css:
  allowed: false
```

Usage:
```yaml
- type: pure-content-card
  title: "Card"
  # ❌ ERROR: CSS not allowed for this type
  css:
    class: "invalid"
```

#### Specific CSS Properties

```yaml
css:
  allowed: true
  properties:
    - "class"
    - "id"
  # style not allowed
```

Usage:
```yaml
- type: limited-css-card
  css:
    class: "valid"
    id: "valid-id"
    # ❌ ERROR: 'style' not allowed
    style: "color: red;"
```

---

## 8. Documentation & Examples

### 8.1 Examples in Schema

```yaml
types:
  - name: "pricing-card"
    description: "Pricing plan card with features list"

    properties:
      name:
        type: string
        required: true
      price:
        type: string
        required: true
      features:
        type: array
        required: true
        items:
          type: string
      cta:
        type: button
        required: true

    examples:
      # Example 1: Basic
      - name: "Starter"
        price: "$9/mo"
        features:
          - "Feature A"
          - "Feature B"
        cta:
          label: "Get Started"
          href: "/signup"

      # Example 2: Featured
      - name: "Pro"
        price: "$29/mo"
        featured: true
        features:
          - "All Starter features"
          - "Feature C"
          - "Feature D"
        cta:
          label: "Start Trial"
          href: "/signup?plan=pro"
          variant: "primary"
```

### 8.2 Inline Documentation

Use `description` fields throughout:

```yaml
types:
  - name: "author-bio"
    description: "Author biography with social links"

    properties:
      name:
        type: string
        required: true
        description: "Author's full name"

      bio:
        type: text
        required: true
        description: "Short biography (markdown supported)"

      avatar:
        type: image
        required: false
        description: "Profile photo (recommended 200x200px)"

      social:
        type: array
        required: false
        description: "Social media links"
        items:
          type: link
```

---

## 9. Validation Rules

### 9.1 Type Validation

Parser validates:
1. **Type exists**: Referenced type must be defined or built-in
2. **Required properties**: All required properties must be present
3. **Property types**: Values match declared types
4. **Constraints**: Min/max, pattern, enum rules are enforced
5. **Children rules**: Nested content follows children rules

### 9.2 Validation Examples

#### Missing Required Property

```yaml
# Schema
types:
  - name: "card"
    properties:
      title:
        type: string
        required: true

# Usage
- type: card
  # ❌ ERROR: Missing required property 'title'
```

#### Type Mismatch

```yaml
# Schema
types:
  - name: "card"
    properties:
      count:
        type: number
        required: true

# Usage
- type: card
  count: "five"
  # ❌ ERROR: Expected number, got string
```

#### Constraint Violation

```yaml
# Schema
types:
  - name: "rating"
    properties:
      stars:
        type: number
        required: true
        min: 1
        max: 5

# Usage
- type: rating
  stars: 10
  # ❌ ERROR: Value 10 exceeds maximum 5
```

#### Enum Violation

```yaml
# Schema
types:
  - name: "alert"
    properties:
      level:
        type: string
        required: true
        enum: ["info", "warning", "error"]

# Usage
- type: alert
  level: "critical"
  # ❌ ERROR: 'critical' not in enum [info, warning, error]
```

#### Pattern Violation

```yaml
# Schema
types:
  - name: "contact"
    properties:
      phone:
        type: string
        required: true
        pattern: "^\\d{3}-\\d{3}-\\d{4}$"

# Usage
- type: contact
  phone: "1234567890"
  # ❌ ERROR: Value doesn't match pattern (expects XXX-XXX-XXXX)
```

---

## 10. Complex Schema Examples

### 10.1 E-commerce Product Card

```yaml
types:
  - name: "product-card"
    description: "Product display card for e-commerce"

    properties:
      name:
        type: string
        required: true
        min: 1
        max: 100
        description: "Product name"

      price:
        type: object
        required: true
        properties:
          amount:
            type: number
            required: true
            min: 0
          currency:
            type: string
            required: false
            default: "USD"
            enum: ["USD", "EUR", "GBP"]
          salePrice:
            type: number
            required: false
            min: 0
        description: "Pricing information"

      image:
        type: image
        required: true
        description: "Product image"

      rating:
        type: object
        required: false
        properties:
          stars:
            type: number
            required: true
            min: 0
            max: 5
          count:
            type: number
            required: true
            min: 0
        description: "Customer rating"

      badges:
        type: array
        required: false
        items:
          type: string
          enum: ["new", "sale", "featured", "bestseller"]
        max: 2
        description: "Product badges"

      cta:
        type: button
        required: true
        description: "Add to cart button"

    children:
      allowed: false

    css:
      allowed: true
```

Usage:
```yaml
- type: product-card
  name: "Premium Widget"
  price:
    amount: 99.99
    currency: "USD"
    salePrice: 79.99
  image:
    src: "/products/widget.jpg"
    alt: "Premium Widget"
  rating:
    stars: 4.5
    count: 127
  badges:
    - "sale"
    - "featured"
  cta:
    label: "Add to Cart"
    action: "addToCart"
    variant: "primary"
```

### 10.2 Blog Post

```yaml
types:
  - name: "blog-post"
    description: "Blog post with metadata and content"

    properties:
      title:
        type: heading
        required: true
        description: "Post title"

      excerpt:
        type: text
        required: false
        description: "Post excerpt"

      author:
        type: object
        required: true
        properties:
          name:
            type: string
            required: true
          avatar:
            type: image
            required: false
          bio:
            type: string
            required: false
        description: "Post author"

      publishedDate:
        type: string
        required: true
        pattern: "^\\d{4}-\\d{2}-\\d{2}$"
        description: "Publish date (YYYY-MM-DD)"

      category:
        type: string
        required: true
        enum:
          - "technology"
          - "design"
          - "business"
          - "marketing"
        description: "Post category"

      tags:
        type: array
        required: false
        items:
          type: string
        min: 1
        max: 5
        description: "Post tags"

      featuredImage:
        type: image
        required: true
        description: "Featured image"

    children:
      allowed: true
      types:
        - "heading"
        - "text"
        - "image"
        - "video"
        - "list"
        - "quote"
      min: 1
      description: "Post content sections"

    css:
      allowed: true
```

### 10.3 Timeline Event

```yaml
types:
  - name: "timeline-event"
    description: "Event item for timeline display"

    properties:
      date:
        type: string
        required: true
        description: "Event date"

      title:
        type: string
        required: true
        min: 1
        max: 100
        description: "Event title"

      description:
        type: text
        required: false
        description: "Event description"

      icon:
        type: image
        required: false
        description: "Event icon"

      type:
        type: string
        required: false
        default: "default"
        enum:
          - "default"
          - "milestone"
          - "achievement"
          - "release"
        description: "Event type"

    children:
      allowed: false

    css:
      allowed: true

  - name: "timeline"
    description: "Timeline container for events"

    properties:
      title:
        type: heading
        required: false
        description: "Timeline title"

      orientation:
        type: string
        required: false
        default: "vertical"
        enum: ["vertical", "horizontal"]
        description: "Timeline orientation"

    children:
      allowed: true
      types: ["timeline-event"]
      min: 2
      description: "Timeline events"

    css:
      allowed: true
```

---

## 11. Best Practices

### 11.1 Schema Design

✅ **DO**:
- Use clear, descriptive type names (kebab-case)
- Document types with description fields
- Provide examples in schema
- Use constraints (min, max, pattern) for data quality
- Keep type definitions focused and single-purpose
- Use type inheritance for variations

❌ **DON'T**:
- Create overly complex nested structures
- Use generic names like "component1"
- Skip documentation
- Make everything required (use sensible defaults)
- Duplicate type definitions

### 11.2 Property Definitions

✅ **DO**:
- Mark truly required fields as required
- Provide default values when sensible
- Use enums for fixed options
- Add min/max constraints for numbers and strings
- Use patterns for format validation (email, phone, etc.)

❌ **DON'T**:
- Make everything optional (lose type safety)
- Skip constraints (allow invalid data)
- Use complex nested objects when a simple type works

### 11.3 Children Rules

✅ **DO**:
- Be explicit about allowed children
- Use `allowed: false` for leaf nodes
- Specify types when only certain children are valid
- Set reasonable min/max limits

❌ **DON'T**:
- Allow unrestricted nesting (causes complexity)
- Skip children rules entirely

### 11.4 Organization

✅ **DO**:
- Group related types in schema files
- Use separate schema files for different domains
- Import only needed schemas
- Version schema files for breaking changes

❌ **DON'T**:
- Put all types in one giant file
- Mix unrelated type definitions
- Import unused schemas

---

## 12. Schema Validation

### 12.1 Schema File Validation

The parser should validate schema files for:

1. **Valid structure**: Conforms to schema specification
2. **No duplicate type names**: Each type name is unique
3. **Valid property types**: All referenced types exist
4. **Valid inheritance**: Extended types exist
5. **Valid constraints**: Min < max, valid patterns, etc.
6. **No circular inheritance**: Type A extends B extends A

### 12.2 Runtime Validation

When parsing content files, validate:

1. **Type exists**: Used types are defined or built-in
2. **Required properties**: All required props present
3. **Type matching**: Values match property types
4. **Constraint compliance**: All constraints satisfied
5. **Children rules**: Nested content follows rules

---

## 13. Future Considerations

Potential v2.0 schema features:

### 13.1 Computed Properties

```yaml
types:
  - name: "product"
    properties:
      price:
        type: number
      tax:
        type: number
      total:
        type: number
        computed: "${price + tax}"
```

### 13.2 Conditional Properties

```yaml
types:
  - name: "form-field"
    properties:
      type:
        type: string
        enum: ["text", "email", "select"]
      options:
        type: array
        required:
          if: "type === 'select'"
```

### 13.3 Property Transforms

```yaml
types:
  - name: "post"
    properties:
      slug:
        type: string
        transform: "slugify(title)"
```

---

**End of Schema System Specification**
