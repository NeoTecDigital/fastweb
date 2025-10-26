# FastWeb Content (.fwc) Specification v1.0

## 1. Introduction

### 1.1 Philosophy

FastWeb Content (.fwc) is a declarative content format designed to solve the gap between content generation and website templating. It enables:

- **Content-first authoring**: Separate content from presentation code
- **LLM-friendly generation**: Clean, hierarchical structure optimized for AI content generation
- **Human readability**: Intuitive YAML-based syntax
- **Template agnostic**: Works with any templating engine or framework
- **Rapid prototyping**: Generate meaningful websites without navigating code structure

### 1.2 Design Principles

1. **Declarative only**: No logic, conditionals, or loops in content
2. **Explicit over implicit**: Self-documenting structure
3. **Generic primitives**: Content types are presentation-agnostic
4. **Extensible**: User-defined types via schema system
5. **Build-time optimized**: Variables resolved at build when possible, runtime when necessary

### 1.3 Use Cases

- LLM-driven website content generation
- Human content authoring without code knowledge
- Rapid website prototyping
- Content management separate from codebase
- Multi-template content reuse

---

## 2. Syntax

### 2.1 Base Format

FastWeb Content uses YAML syntax with specific conventions:

- **Indentation**: 2 spaces (strict)
- **Comments**: `#` for line comments
- **Data types**: string, number, boolean, array, object, null
- **File extension**: `.fwc`

### 2.2 Data Types

```yaml
# String
text: "Hello World"
text: Hello World  # Quotes optional for simple strings

# Number
count: 42
price: 19.99

# Boolean
enabled: true
visible: false

# Array
items:
  - "Item 1"
  - "Item 2"
  - "Item 3"

# Object
meta:
  title: "Page Title"
  description: "Page description"

# Null
value: null
```

### 2.3 Multiline Strings

```yaml
# Literal block (preserves newlines)
content: |
  This is line one.
  This is line two.
  This is line three.

# Folded block (joins lines)
description: >
  This long description
  will be joined into
  a single line.
```

---

## 3. Document Structure

### 3.1 Root Elements

Every `.fwc` file MUST contain ONE of these root elements:

```yaml
# Full page definition
page:
  # ...

# Reusable component library
components:
  # ...

# Type schema definitions
types:
  # ...
```

### 3.2 Page Structure

```yaml
page:
  type: string                # Page type identifier (optional)
  meta: object                # Page metadata (optional)
  imports: array              # External file imports (optional)
  variables: object           # Build/runtime variables (optional)
  data: array                 # External data sources (optional)
  components: array           # Local component definitions (optional)
  sections: array             # Page content sections (required)
```

**Example**:
```yaml
page:
  type: "landing"

  meta:
    title: "Welcome to FastWeb"
    description: "Build websites faster"
    keywords:
      - "web development"
      - "static sites"

  variables:
    companyName: "FastWeb"
    year: ${runtime.year}

  sections:
    - type: hero
      heading:
        text: "Welcome to ${companyName}"
```

---

## 4. Import System

### 4.1 Import Syntax

Imports are defined at the page level and use top-level namespacing:

```yaml
page:
  imports:
    - path: "components/shared.fwc"
      namespace: "shared"

    - path: "components/ui.fwc"
      namespace: "ui"

    - path: "schema/custom-types.fwc"
      # No namespace = merge into global scope

  sections:
    - ref: shared.header
    - ref: ui.hero
```

### 4.2 Import Properties

```yaml
imports:
  - path: string              # File path (required)
    namespace: string         # Namespace identifier (optional)
    lazy: boolean             # Lazy load (optional, default: false)
```

### 4.3 Path Resolution

- **Relative paths**: Resolved from current file location
  ```yaml
  path: "./components/header.fwc"
  path: "../shared/footer.fwc"
  ```

- **Absolute paths**: Resolved from project root
  ```yaml
  path: "/components/header.fwc"
  ```

- **Alias paths**: Configured in build tool
  ```yaml
  path: "@/components/header.fwc"
  ```

### 4.4 Namespace Usage

```yaml
# With namespace
imports:
  - path: "components.fwc"
    namespace: "comp"

sections:
  - ref: comp.header

# Without namespace (global merge)
imports:
  - path: "components.fwc"

sections:
  - ref: header
```

### 4.5 Circular Dependency Handling

Circular imports are **NOT ALLOWED** and will result in a parser error.

```yaml
# ❌ INVALID: file-a.fwc imports file-b.fwc which imports file-a.fwc
# Parser will detect and error
```

---

## 5. Type System

### 5.1 Core Primitives

Built-in content primitives (see `PRIMITIVES.md` for full reference):

**Content Types**:
- `text` - Text content with optional markdown
- `heading` - Heading with level (1-6)
- `image` - Image with source and alt text
- `video` - Video embed
- `link` - Hyperlink
- `list` - Ordered or unordered list
- `table` - Data table

**Action Types**:
- `button` - Call-to-action button
- `form` - Form container
- `input` - Form input field

**Container Types**:
- `section` - Generic container
- `div` - Generic block container
- `span` - Generic inline container

### 5.2 Common Section Types

Pre-defined semantic section types:

- `hero` - Hero section
- `features` - Features grid/list
- `testimonials` - Customer testimonials
- `pricing` - Pricing tables
- `cta` - Call-to-action section
- `footer` - Page footer
- `header` - Page header/navigation

### 5.3 User-Defined Types

Users can define custom types via schema definitions (see `SCHEMA.md`):

**Inline Schema**:
```yaml
page:
  types:
    - name: "testimonial-card"
      properties:
        quote:
          type: string
          required: true
        author:
          type: string
          required: true
```

**External Schema**:
```yaml
page:
  imports:
    - path: "schema/types.fwc"

  sections:
    - type: testimonial-card
      quote: "Amazing product!"
      author: "Jane Doe"
```

---

## 6. CSS Integration

### 6.1 CSS Properties

All elements support optional CSS integration:

```yaml
css:
  id: string                  # Element ID (optional)
  class: string | array       # CSS class(es) (optional)
  style: string               # Inline CSS (optional)
```

### 6.2 Usage Examples

```yaml
# ID only
section:
  type: hero
  css:
    id: "main-hero"

# Classes (string)
section:
  type: hero
  css:
    class: "hero-section theme-dark"

# Classes (array)
section:
  type: hero
  css:
    class:
      - "hero-section"
      - "theme-dark"
      - "full-height"

# Inline styles
section:
  type: hero
  css:
    style: "background-color: #1a1a1a; padding: 4rem 0;"

# Multiline styles
section:
  type: hero
  css:
    style: |
      background-image: url('/hero-bg.jpg');
      background-size: cover;
      background-position: center;

# All combined
section:
  type: hero
  css:
    id: "main-hero"
    class:
      - "hero-section"
      - "theme-dark"
    style: "min-height: 100vh;"
```

### 6.3 CSS Custom Properties (Variables)

Inline CSS supports CSS custom properties:

```yaml
section:
  type: hero
  css:
    style: |
      --primary-color: #3B82F6;
      --spacing: 2rem;
      background-color: var(--primary-color);
      padding: var(--spacing);
```

### 6.4 CSS Scope

- `id` must be unique within the document
- `class` can be reused across elements
- `style` is scoped to the element

---

## 7. Variables & Data Binding

### 7.1 Variable Syntax

Variables use `${...}` interpolation syntax:

```yaml
text: "Welcome to ${companyName}"
href: "${baseUrl}/contact"
year: ${runtime.year}
```

### 7.2 Variable Declaration

**Page-level variables**:
```yaml
page:
  variables:
    companyName: "FastWeb"
    tagline: "Build websites faster"
    ctaUrl: "/get-started"

  sections:
    - type: hero
      heading:
        text: "${companyName} - ${tagline}"
```

**External data sources**:
```yaml
page:
  data:
    - source: "data/config.json"
      namespace: "config"

    - source: "data/products.yaml"
      namespace: "products"

  sections:
    - type: hero
      heading:
        text: "Welcome to ${config.companyName}"

    - type: product-grid
      items: ${products.list}
```

### 7.3 Runtime Variables

Built-in runtime variable providers:

```yaml
# Date/Time
${runtime.year}           # Current year (e.g., 2025)
${runtime.date}           # Current date (ISO 8601)
${runtime.timestamp}      # Unix timestamp
${runtime.datetime}       # Full datetime string

# Environment
${env.NODE_ENV}          # Environment variables
${env.API_URL}
${env.*}                 # Any environment variable

# Routing (if supported by template engine)
${route.path}            # Current route path
${route.params.id}       # Route parameters
${query.search}          # URL query parameters

# Locale/i18n
${runtime.locale}        # User locale (e.g., "en-US")
${runtime.language}      # User language (e.g., "en")
```

### 7.4 External Variable Sources

**Application exports** (forward declarations):

```yaml
page:
  data:
    - source: "extern:app"
      namespace: "app"
      exports:
        - "user"
        - "session"
        - "cart"

  sections:
    - type: header
      greeting: "Hello, ${app.user.name}"

    - type: cart-summary
      itemCount: ${app.cart.items.length}
```

The `extern:` prefix indicates external runtime data provided by the application.

### 7.5 Variable Resolution Order

1. Page-level `variables` (highest priority)
2. Imported data via `data` sources
3. Runtime providers (`runtime.*`, `env.*`, etc.)
4. External application exports (`extern:*`)
5. Default values (if specified in schema)

### 7.6 Build-time vs Runtime

**Build-time resolution** (preferred for performance):
```yaml
variables:
  version: "1.0.0"        # Static, resolved at build
  year: ${runtime.year}   # Can be resolved at build time
```

**Runtime resolution** (dynamic):
```yaml
data:
  - source: "extern:app"
    namespace: "app"

sections:
  - greeting: "${app.user.name}"  # Must be resolved at runtime
```

The parser should optimize for build-time resolution when possible.

---

## 8. Reference System

### 8.1 Component Definitions

Define reusable components at page or file level:

```yaml
page:
  components:
    - id: primary-cta
      type: button
      label: "Get Started Free"
      href: "/signup"
      variant: "primary"
      css:
        class: "cta-button"

    - id: site-header
      type: header
      logo:
        src: "/logo.svg"
        alt: "FastWeb"
      nav:
        - label: "Features"
          href: "/features"
        - label: "Pricing"
          href: "/pricing"
```

### 8.2 Reference Usage

Reference components using `ref`:

```yaml
sections:
  - ref: site-header

  - type: hero
    actions:
      - ref: primary-cta
```

### 8.3 Namespaced References

References from imports use namespace prefix:

```yaml
imports:
  - path: "components/shared.fwc"
    namespace: "shared"

sections:
  - ref: shared.header
  - ref: shared.footer
```

### 8.4 Reference Overrides

References can override specific properties:

```yaml
components:
  - id: base-cta
    type: button
    label: "Click Me"
    variant: "primary"

sections:
  - ref: base-cta
    override:
      label: "Get Started"
      href: "/signup"

  - ref: base-cta
    override:
      label: "Learn More"
      href: "/docs"
      variant: "secondary"
```

**Override rules**:
- Overrides are shallow merged (top-level properties only)
- Deep merging requires explicit nested overrides:
  ```yaml
  - ref: complex-component
    override:
      css:
        class:
          - "additional-class"  # Replaces entire class array
  ```

### 8.5 Nested References

Components can reference other components:

```yaml
components:
  - id: cta-button
    type: button
    label: "Get Started"

  - id: hero-section
    type: hero
    heading:
      text: "Welcome"
    actions:
      - ref: cta-button
```

### 8.6 Reference Resolution

1. Local components (current file)
2. Namespaced imports
3. Global imports (no namespace)

**Error on unresolved reference**: Parser must throw error if ref cannot be resolved.

---

## 9. Validation

### 9.1 Validation Configuration

```yaml
# fwc.config.yaml or similar
fwc:
  validation:
    mode: "strict"              # strict | permissive | warn
    unknownTypes: "error"       # error | warn | allow
    unknownProps: "warn"        # error | warn | allow
    requiredProps: "error"      # error | warn
    typeChecking: true          # Enable type validation
    schema: "schema/types.fwc"  # Default schema file
```

### 9.2 Validation Modes

**Strict Mode** (`mode: "strict"`):
- Unknown types → error
- Unknown properties → error
- Missing required properties → error
- Type mismatches → error

**Permissive Mode** (`mode: "permissive"`):
- Unknown types → allow (pass to template)
- Unknown properties → allow
- Missing required properties → warn
- Type mismatches → warn

**Warn Mode** (`mode: "warn"`):
- Unknown types → warn
- Unknown properties → warn
- Missing required properties → warn
- Type mismatches → warn

### 9.3 Type Validation

When `typeChecking: true`:

```yaml
# Schema defines expected type
types:
  - name: "custom-card"
    properties:
      count:
        type: number
        required: true

# Usage - validation applied
sections:
  - type: custom-card
    count: "42"  # ❌ ERROR: Expected number, got string
```

### 9.4 Required Properties

```yaml
# Schema
types:
  - name: "testimonial"
    properties:
      quote:
        type: string
        required: true
      author:
        type: string
        required: true

# Usage
sections:
  - type: testimonial
    quote: "Great product!"
    # ❌ ERROR: Missing required property 'author'
```

### 9.5 Error Messages

Parser should provide clear, actionable error messages:

```
ERROR: Unknown type 'testimonal' at line 42
  Did you mean 'testimonial'?

ERROR: Missing required property 'author' for type 'testimonial' at line 56
  Required properties: quote, author

WARNING: Unknown property 'backgroundColor' for type 'hero' at line 23
  Did you mean to use css.style instead?
```

---

## 10. File Organization

### 10.1 File Structure

**Single-file** (simple sites):
```
/content/
  home.fwc
  about.fwc
  contact.fwc
```

**Multi-file** (complex sites):
```
/content/
  pages/
    home.fwc
    about.fwc
    products/
      index.fwc
      detail.fwc
  components/
    shared.fwc
    ui.fwc
  schema/
    types.fwc
  data/
    config.yaml
    products.json
```

### 10.2 Naming Conventions

**Recommended**:
- `kebab-case` for file names: `my-page.fwc`
- `camelCase` for component IDs: `primaryCta`
- `kebab-case` for custom types: `testimonial-card`
- `UPPER_CASE` for constants in variables

### 10.3 Import Paths

```yaml
# Relative to current file
imports:
  - path: "./shared.fwc"
  - path: "../components/header.fwc"

# Absolute from project root
imports:
  - path: "/content/components/shared.fwc"

# Alias (configured in build tool)
imports:
  - path: "@/components/shared.fwc"
  - path: "@content/shared.fwc"
```

---

## 11. Reserved Keywords

The following keywords are RESERVED and cannot be used as custom property names:

**Root level**:
- `page`
- `components`
- `types`
- `imports`
- `variables`
- `data`
- `sections`
- `meta`

**Common properties**:
- `type`
- `id`
- `ref`
- `override`
- `css`
- `namespace`
- `source`
- `exports`
- `extern`

**Runtime/Environment**:
- `runtime`
- `env`
- `route`
- `query`

**Schema**:
- `name`
- `description`
- `properties`
- `required`
- `default`
- `children`
- `allowed`
- `min`
- `max`

**Validation**:
- `fwc`
- `validation`
- `mode`

---

## 12. Best Practices

### 12.1 Content Organization

✅ **DO**:
- Keep content files focused on single pages or logical sections
- Use imports for shared components
- Define reusable components at the top
- Group related content in nested folders
- Use meaningful, descriptive IDs and types

❌ **DON'T**:
- Mix multiple unrelated pages in one file
- Duplicate component definitions across files
- Use generic IDs like `button1`, `section2`
- Deeply nest imports (max 3 levels recommended)

### 12.2 Variable Usage

✅ **DO**:
- Use variables for repeated values (brand name, URLs, etc.)
- Prefer build-time variables when possible
- Use external data sources for large datasets
- Document external application exports

❌ **DON'T**:
- Hardcode values that might change
- Use variables for one-off values
- Mix variable naming conventions

### 12.3 Component Definitions

✅ **DO**:
- Define components in separate files for reusability
- Use descriptive component IDs
- Leverage reference overrides for variations
- Document component purpose

❌ **DON'T**:
- Define identical components in multiple files
- Create overly complex nested components
- Override too many properties (consider creating new component)

### 12.4 CSS Integration

✅ **DO**:
- Use semantic class names
- Leverage CSS custom properties for theming
- Keep inline styles minimal
- Use external stylesheets for complex styling

❌ **DON'T**:
- Put all styles inline
- Use generic class names like `div1`, `text-blue`
- Duplicate styles across elements

### 12.5 Type Definitions

✅ **DO**:
- Define custom types in centralized schema files
- Document type properties and usage
- Use type validation to catch errors early
- Keep type definitions simple and focused

❌ **DON'T**:
- Create overly complex type hierarchies
- Duplicate type definitions
- Use types for one-off components

### 12.6 Performance Considerations

✅ **DO**:
- Resolve variables at build time when possible
- Use lazy imports for large component libraries
- Keep import chains shallow
- Minimize external data sources

❌ **DON'T**:
- Load all components eagerly
- Fetch large datasets at runtime unnecessarily
- Create circular or complex dependency chains

---

## 13. Future Considerations

The following features are NOT part of v1.0 but may be considered for future versions:

### 13.1 Conditionals
```yaml
# Potential future syntax
- type: banner
  if: ${env.NODE_ENV == 'development'}
  text: "Development Mode"
```

### 13.2 Loops
```yaml
# Potential future syntax
- type: card-grid
  for: item in ${products}
  card:
    title: ${item.name}
    price: ${item.price}
```

### 13.3 Functions/Transforms
```yaml
# Potential future syntax
text: ${uppercase(companyName)}
date: ${formatDate(runtime.date, 'YYYY-MM-DD')}
```

### 13.4 Localization
```yaml
# Potential future syntax
text:
  en: "Welcome"
  es: "Bienvenido"
  fr: "Bienvenue"
```

---

## 14. Version History

**v1.0** (Current)
- Initial specification
- Core primitives
- Import system
- Variable/data binding
- CSS integration
- Reference system
- User-defined types via schema
- Validation modes

---

## 15. Specification Compliance

A parser/interpreter is compliant with this specification if it:

1. ✅ Correctly parses all valid `.fwc` syntax
2. ✅ Implements the full import system with circular dependency detection
3. ✅ Supports all core primitive types (see `PRIMITIVES.md`)
4. ✅ Implements variable interpolation with build-time optimization
5. ✅ Supports external data sources
6. ✅ Implements the reference system with overrides
7. ✅ Supports CSS integration (id, class, style)
8. ✅ Implements user-defined type schemas
9. ✅ Provides configurable validation modes
10. ✅ Generates clear, actionable error messages

---

## 16. References

- **PRIMITIVES.md** - Complete reference of built-in types
- **SCHEMA.md** - User-defined type schema specification
- **EXAMPLES.md** - Real-world usage examples
- **PARSER-SPEC.md** - Parser implementation guide

---

**End of Specification v1.0**
