# FastWeb Content Primitives Reference

Complete reference for all built-in primitive types in `.fwc` format.

---

## Content Primitives

### text

Plain or markdown-formatted text content.

**Properties**:
```yaml
text:
  content: string             # Text content (required)
  format: string              # "plain" | "markdown" (optional, default: "plain")
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple text
- type: text
  content: "This is a simple paragraph."

# With markdown
- type: text
  content: "This text has **bold** and *italic* formatting."
  format: "markdown"

# Multiline text
- type: text
  content: |
    This is a longer paragraph
    that spans multiple lines
    in the source file.

# With CSS
- type: text
  content: "Styled text"
  css:
    class: "lead-text"
    style: "font-size: 1.25rem;"
```

---

### heading

Heading with configurable level (h1-h6).

**Properties**:
```yaml
heading:
  text: string                # Heading text (required)
  level: number               # 1-6 (optional, default: 2)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# H2 (default)
- type: heading
  text: "Welcome to FastWeb"

# H1
- type: heading
  text: "Main Page Title"
  level: 1

# H3 with styling
- type: heading
  text: "Section Title"
  level: 3
  css:
    class: "section-heading"
    id: "features"
```

---

### image

Image with source, alt text, and optional dimensions.

**Properties**:
```yaml
image:
  src: string                 # Image source URL or path (required)
  alt: string                 # Alt text for accessibility (required)
  width: number               # Width in pixels (optional)
  height: number              # Height in pixels (optional)
  loading: string             # "lazy" | "eager" (optional, default: "lazy")
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple image
- type: image
  src: "/images/hero.jpg"
  alt: "Hero image showing product"

# With dimensions
- type: image
  src: "/images/logo.svg"
  alt: "FastWeb logo"
  width: 200
  height: 60

# Eager loading (above fold)
- type: image
  src: "/images/hero.jpg"
  alt: "Hero image"
  loading: "eager"

# With styling
- type: image
  src: "/images/profile.jpg"
  alt: "Profile photo"
  css:
    class: "rounded-full"
    style: "max-width: 300px;"
```

---

### video

Video embed or native video element.

**Properties**:
```yaml
video:
  src: string                 # Video source URL (required if not using embed)
  embed: string               # Embed code/URL (required if not using src)
  poster: string              # Poster image URL (optional)
  width: number               # Width in pixels (optional)
  height: number              # Height in pixels (optional)
  autoplay: boolean           # Auto-play video (optional, default: false)
  loop: boolean               # Loop video (optional, default: false)
  muted: boolean              # Mute video (optional, default: false)
  controls: boolean           # Show controls (optional, default: true)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Native video
- type: video
  src: "/videos/demo.mp4"
  poster: "/images/video-poster.jpg"
  width: 1920
  height: 1080
  controls: true

# YouTube embed
- type: video
  embed: "https://www.youtube.com/embed/dQw4w9WgXcQ"
  width: 560
  height: 315

# Autoplay background video
- type: video
  src: "/videos/background.mp4"
  autoplay: true
  loop: true
  muted: true
  controls: false
```

---

### link

Hyperlink with optional target and styling.

**Properties**:
```yaml
link:
  href: string                # Link destination (required)
  label: string               # Link text (required)
  target: string              # "_self" | "_blank" | "_parent" | "_top" (optional, default: "_self")
  rel: string                 # Link relationship (optional, e.g., "noopener noreferrer")
  title: string               # Tooltip text (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple link
- type: link
  href: "/about"
  label: "Learn more about us"

# External link (new tab)
- type: link
  href: "https://example.com"
  label: "Visit our partner"
  target: "_blank"
  rel: "noopener noreferrer"

# Link with tooltip
- type: link
  href: "/docs"
  label: "Documentation"
  title: "Read the full documentation"

# Styled link
- type: link
  href: "/contact"
  label: "Get in touch"
  css:
    class: "text-primary underline"
```

---

### list

Ordered or unordered list of items.

**Properties**:
```yaml
list:
  items: array                # List items (required)
  ordered: boolean            # true = <ol>, false = <ul> (optional, default: false)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Unordered list (default)
- type: list
  items:
    - "First item"
    - "Second item"
    - "Third item"

# Ordered list
- type: list
  ordered: true
  items:
    - "Step one"
    - "Step two"
    - "Step three"

# Styled list
- type: list
  items:
    - "Feature A"
    - "Feature B"
    - "Feature C"
  css:
    class: "feature-list"

# Complex list items (objects)
- type: list
  items:
    - text: "Item with details"
      subtext: "Additional information"
    - text: "Another item"
      icon: "/icons/check.svg"
```

---

### table

Data table with headers and rows.

**Properties**:
```yaml
table:
  headers: array              # Column headers (optional)
  rows: array                 # Table rows (required)
  caption: string             # Table caption (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple table
- type: table
  headers:
    - "Name"
    - "Email"
    - "Role"
  rows:
    - ["John Doe", "john@example.com", "Developer"]
    - ["Jane Smith", "jane@example.com", "Designer"]
    - ["Bob Johnson", "bob@example.com", "Manager"]

# Table with caption
- type: table
  caption: "Team Members"
  headers:
    - "Name"
    - "Department"
  rows:
    - ["Alice", "Engineering"]
    - ["Bob", "Sales"]

# Table without headers
- type: table
  rows:
    - ["Q1", "$50,000", "Target met"]
    - ["Q2", "$65,000", "Exceeded"]
    - ["Q3", "$48,000", "Below target"]

# Styled table
- type: table
  headers:
    - "Product"
    - "Price"
  rows:
    - ["Widget A", "$19.99"]
    - ["Widget B", "$29.99"]
  css:
    class: "pricing-table"
```

---

## Action Primitives

### button

Call-to-action button with optional link or action.

**Properties**:
```yaml
button:
  label: string               # Button text (required)
  href: string                # Link destination (optional)
  action: string              # Action identifier for JS binding (optional)
  variant: string             # Visual variant (optional, template-defined)
  disabled: boolean           # Disable button (optional, default: false)
  type: string                # "button" | "submit" | "reset" (optional, default: "button")
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Link button
- type: button
  label: "Get Started"
  href: "/signup"

# Button with variant
- type: button
  label: "Learn More"
  href: "/docs"
  variant: "secondary"

# Action button (for JS binding)
- type: button
  label: "Add to Cart"
  action: "addToCart"
  variant: "primary"

# Submit button (for forms)
- type: button
  label: "Submit"
  type: "submit"
  variant: "primary"

# Styled button
- type: button
  label: "Download"
  href: "/download"
  css:
    class: "btn-large btn-primary"
    id: "download-btn"
```

---

### form

Form container with inputs and submit button.

**Properties**:
```yaml
form:
  action: string              # Form submission URL or action (optional)
  method: string              # "GET" | "POST" (optional, default: "POST")
  fields: array               # Form fields (required)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Contact form
- type: form
  action: "/api/contact"
  method: "POST"
  fields:
    - type: input
      name: "name"
      label: "Name"
      required: true

    - type: input
      name: "email"
      inputType: "email"
      label: "Email"
      required: true

    - type: textarea
      name: "message"
      label: "Message"
      rows: 5

    - type: button
      label: "Send Message"
      buttonType: "submit"
      variant: "primary"
```

---

### input

Form input field.

**Properties**:
```yaml
input:
  name: string                # Input name (required)
  label: string               # Input label (optional)
  inputType: string           # HTML input type (optional, default: "text")
  placeholder: string         # Placeholder text (optional)
  value: string               # Default value (optional)
  required: boolean           # Required field (optional, default: false)
  disabled: boolean           # Disabled field (optional, default: false)
  min: number                 # Min value (for number/date types, optional)
  max: number                 # Max value (for number/date types, optional)
  pattern: string             # Validation pattern (optional)
  css: object                 # CSS properties (optional)
```

**Input types**:
- `text`, `email`, `password`, `number`, `tel`, `url`
- `date`, `time`, `datetime-local`
- `checkbox`, `radio`
- `file`, `hidden`

**Examples**:
```yaml
# Text input
- type: input
  name: "username"
  label: "Username"
  placeholder: "Enter your username"
  required: true

# Email input
- type: input
  name: "email"
  inputType: "email"
  label: "Email Address"
  required: true

# Number input with range
- type: input
  name: "quantity"
  inputType: "number"
  label: "Quantity"
  min: 1
  max: 100
  value: 1

# Checkbox
- type: input
  name: "subscribe"
  inputType: "checkbox"
  label: "Subscribe to newsletter"

# Password input
- type: input
  name: "password"
  inputType: "password"
  label: "Password"
  required: true
  pattern: "^(?=.*[A-Za-z])(?=.*\\d)[A-Za-z\\d]{8,}$"
```

---

### textarea

Multi-line text input.

**Properties**:
```yaml
textarea:
  name: string                # Input name (required)
  label: string               # Input label (optional)
  placeholder: string         # Placeholder text (optional)
  value: string               # Default value (optional)
  rows: number                # Number of rows (optional, default: 3)
  cols: number                # Number of columns (optional)
  required: boolean           # Required field (optional, default: false)
  disabled: boolean           # Disabled field (optional, default: false)
  maxlength: number           # Maximum character count (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple textarea
- type: textarea
  name: "message"
  label: "Your Message"
  rows: 5
  placeholder: "Enter your message here..."

# With max length
- type: textarea
  name: "bio"
  label: "Bio"
  rows: 4
  maxlength: 500
  placeholder: "Tell us about yourself (max 500 characters)"
```

---

### select

Dropdown selection input.

**Properties**:
```yaml
select:
  name: string                # Input name (required)
  label: string               # Input label (optional)
  options: array              # Select options (required)
  value: string               # Default selected value (optional)
  required: boolean           # Required field (optional, default: false)
  disabled: boolean           # Disabled field (optional, default: false)
  multiple: boolean           # Allow multiple selections (optional, default: false)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Simple select
- type: select
  name: "country"
  label: "Country"
  options:
    - "United States"
    - "Canada"
    - "United Kingdom"
    - "Australia"

# With values (different from labels)
- type: select
  name: "plan"
  label: "Select Plan"
  options:
    - label: "Free Plan"
      value: "free"
    - label: "Pro Plan - $9/mo"
      value: "pro"
    - label: "Enterprise Plan - $99/mo"
      value: "enterprise"
  value: "free"

# Multiple select
- type: select
  name: "interests"
  label: "Interests"
  multiple: true
  options:
    - "Technology"
    - "Design"
    - "Business"
    - "Marketing"
```

---

## Container Primitives

### section

Generic container for grouping content.

**Properties**:
```yaml
section:
  type: string                # Section type/semantic name (optional)
  variant: string             # Visual variant (optional)
  content: array              # Nested content (optional)
  children: array             # Alias for content (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Generic section
- type: section
  content:
    - type: heading
      text: "About Us"
      level: 2
    - type: text
      content: "We build amazing websites."

# Semantic section
- type: section
  variant: "hero"
  css:
    class: "hero-section"
  content:
    - type: heading
      text: "Welcome"
      level: 1
```

---

### div

Generic block-level container (maps to `<div>`).

**Properties**:
```yaml
div:
  content: array              # Nested content (optional)
  children: array             # Alias for content (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Container div
- type: div
  css:
    class: "container"
  content:
    - type: heading
      text: "Content"
    - type: text
      content: "Wrapped in a div"

# Grid container
- type: div
  css:
    class: "grid grid-cols-3 gap-4"
  content:
    - type: div
      css:
        class: "col-span-1"
      content:
        - type: text
          content: "Column 1"
```

---

### span

Generic inline container (maps to `<span>`).

**Properties**:
```yaml
span:
  text: string                # Text content (optional)
  content: array              # Nested content (optional)
  css: object                 # CSS properties (optional)
```

**Examples**:
```yaml
# Inline styled text
- type: span
  text: "highlighted text"
  css:
    class: "text-primary font-bold"

# Wrapper for inline elements
- type: text
  content:
    - "This is "
    - type: span
      text: "important"
      css:
        class: "font-bold"
    - " text."
```

---

## Semantic Section Types

These are pre-defined semantic section types that use the `section` primitive with specific `type` values.

### hero

Hero section (typically at top of page).

**Common properties**:
```yaml
hero:
  heading: object             # Heading primitive
  subheading: object          # Text or heading primitive
  text: object                # Text primitive
  image: object               # Image primitive
  video: object               # Video primitive
  actions: array              # Array of button primitives
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: hero
  heading:
    text: "Build Websites Faster"
    level: 1
  subheading:
    text: "The modern content format for rapid web development"
  actions:
    - type: button
      label: "Get Started"
      href: "/signup"
      variant: "primary"
    - type: button
      label: "View Demo"
      href: "/demo"
      variant: "secondary"
  image:
    src: "/images/hero.jpg"
    alt: "Hero image"
  css:
    class: "hero-gradient"
```

---

### features

Features section (grid or list of features).

**Common properties**:
```yaml
features:
  heading: object             # Heading primitive
  subheading: object          # Text primitive
  items: array                # Array of feature items
  columns: number             # Grid columns (optional)
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: features
  heading:
    text: "Key Features"
    level: 2
  columns: 3
  items:
    - icon:
        src: "/icons/speed.svg"
        alt: "Speed icon"
      heading:
        text: "Lightning Fast"
        level: 3
      text:
        content: "Build websites in minutes, not hours"

    - icon:
        src: "/icons/simple.svg"
        alt: "Simplicity icon"
      heading:
        text: "Simple Syntax"
        level: 3
      text:
        content: "Clean, intuitive YAML-based format"

    - icon:
        src: "/icons/powerful.svg"
        alt: "Power icon"
      heading:
        text: "Powerful"
        level: 3
      text:
        content: "Extensible with custom types and components"
```

---

### testimonials

Customer testimonials section.

**Common properties**:
```yaml
testimonials:
  heading: object             # Heading primitive
  items: array                # Array of testimonial items
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: testimonials
  heading:
    text: "What Our Customers Say"
    level: 2
  items:
    - quote: "FastWeb changed how we build websites!"
      author: "Jane Doe"
      role: "CEO, TechCorp"
      avatar:
        src: "/images/jane.jpg"
        alt: "Jane Doe"
      rating: 5

    - quote: "Incredible productivity boost for our team."
      author: "John Smith"
      role: "CTO, StartupXYZ"
      avatar:
        src: "/images/john.jpg"
        alt: "John Smith"
      rating: 5
```

---

### pricing

Pricing tables/cards section.

**Common properties**:
```yaml
pricing:
  heading: object             # Heading primitive
  subheading: object          # Text primitive
  plans: array                # Array of pricing plans
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: pricing
  heading:
    text: "Simple, Transparent Pricing"
    level: 2
  plans:
    - name: "Starter"
      price: "$9"
      period: "per month"
      features:
        - "Up to 10 pages"
        - "Basic templates"
        - "Email support"
      cta:
        type: button
        label: "Start Free Trial"
        href: "/signup?plan=starter"

    - name: "Professional"
      price: "$29"
      period: "per month"
      featured: true
      features:
        - "Unlimited pages"
        - "Premium templates"
        - "Priority support"
        - "Custom domain"
      cta:
        type: button
        label: "Start Free Trial"
        href: "/signup?plan=pro"
        variant: "primary"

    - name: "Enterprise"
      price: "Custom"
      features:
        - "Everything in Pro"
        - "Dedicated support"
        - "SLA guarantee"
        - "Custom integrations"
      cta:
        type: button
        label: "Contact Sales"
        href: "/contact"
```

---

### cta

Call-to-action section.

**Common properties**:
```yaml
cta:
  heading: object             # Heading primitive
  text: object                # Text primitive
  actions: array              # Array of button primitives
  image: object               # Image primitive (optional)
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: cta
  heading:
    text: "Ready to Get Started?"
    level: 2
  text:
    content: "Join thousands of developers building faster with FastWeb."
  actions:
    - type: button
      label: "Start Free Trial"
      href: "/signup"
      variant: "primary"
    - type: button
      label: "Schedule Demo"
      href: "/demo"
      variant: "secondary"
  css:
    class: "cta-gradient"
```

---

### header

Page header/navigation.

**Common properties**:
```yaml
header:
  logo: object                # Image or text primitive
  nav: array                  # Array of link or button primitives
  actions: array              # Array of button primitives (CTAs)
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: header
  logo:
    src: "/logo.svg"
    alt: "FastWeb"
    width: 150
  nav:
    - type: link
      href: "/features"
      label: "Features"
    - type: link
      href: "/pricing"
      label: "Pricing"
    - type: link
      href: "/docs"
      label: "Docs"
    - type: link
      href: "/blog"
      label: "Blog"
  actions:
    - type: button
      label: "Sign In"
      href: "/login"
      variant: "ghost"
    - type: button
      label: "Get Started"
      href: "/signup"
      variant: "primary"
```

---

### footer

Page footer.

**Common properties**:
```yaml
footer:
  logo: object                # Image or text primitive
  sections: array             # Footer sections with links
  social: array               # Social media links
  copyright: string           # Copyright text
  css: object                 # CSS properties
```

**Example**:
```yaml
- type: footer
  logo:
    src: "/logo.svg"
    alt: "FastWeb"
  sections:
    - heading:
        text: "Product"
      links:
        - type: link
          href: "/features"
          label: "Features"
        - type: link
          href: "/pricing"
          label: "Pricing"
        - type: link
          href: "/docs"
          label: "Documentation"

    - heading:
        text: "Company"
      links:
        - type: link
          href: "/about"
          label: "About Us"
        - type: link
          href: "/blog"
          label: "Blog"
        - type: link
          href: "/contact"
          label: "Contact"

  social:
    - type: link
      href: "https://twitter.com/fastweb"
      label: "Twitter"
      icon: "/icons/twitter.svg"
    - type: link
      href: "https://github.com/fastweb"
      label: "GitHub"
      icon: "/icons/github.svg"

  copyright: "© 2025 FastWeb. All rights reserved."
```

---

## Property Inheritance

All primitives inherit these common optional properties:

```yaml
# Common to ALL primitives
css:
  id: string                  # Element ID
  class: string | array       # CSS class(es)
  style: string               # Inline CSS

# Common to container primitives
content: array                # Nested content
children: array               # Alias for content
```

---

## Extensibility

These built-in primitives form the foundation. Users can define custom types using the schema system (see `SCHEMA.md`) that build upon or combine these primitives.

**Example of extending**:
```yaml
# In schema.fwc
types:
  - name: "stat-card"
    description: "Statistics display card"
    properties:
      value:
        type: string
        required: true
      label:
        type: string
        required: true
      icon:
        type: image
        required: false
    children:
      allowed: false

# In page.fwc
- type: stat-card
  value: "10,000+"
  label: "Happy Customers"
  icon:
    src: "/icons/users.svg"
    alt: "Users icon"
```

---

**End of Primitives Reference**
