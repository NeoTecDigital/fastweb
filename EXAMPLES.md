# FastWeb Content Examples

Real-world examples demonstrating `.fwc` format usage patterns.

---

## Example 1: Simple Landing Page

A basic landing page with hero, features, and CTA sections.

**File**: `content/home.fwc`

```yaml
page:
  type: "landing"

  meta:
    title: "FastWeb - Build Websites Faster"
    description: "The modern content format for rapid web development"
    keywords:
      - "web development"
      - "content management"
      - "static sites"

  variables:
    companyName: "FastWeb"
    currentYear: ${runtime.year}

  sections:
    # Hero Section
    - type: hero
      heading:
        text: "Build Websites Faster with ${companyName}"
        level: 1
      text:
        content: "The modern content format that separates content from code, optimized for both human authoring and AI generation."
      actions:
        - type: button
          label: "Get Started Free"
          href: "/signup"
          variant: "primary"
        - type: button
          label: "View Documentation"
          href: "/docs"
          variant: "secondary"
      image:
        src: "/images/hero-illustration.svg"
        alt: "FastWeb content visualization"
      css:
        class: "hero-gradient"

    # Features Section
    - type: features
      heading:
        text: "Why Choose FastWeb?"
        level: 2
      subheading:
        text: "Everything you need to create content-first websites"
      columns: 3
      items:
        - icon:
            src: "/icons/lightning.svg"
            alt: "Lightning fast"
          heading:
            text: "Lightning Fast"
            level: 3
          text:
            content: "Build websites in minutes, not hours. Clean syntax optimized for speed."

        - icon:
            src: "/icons/brain.svg"
            alt: "AI-friendly"
          heading:
            text: "AI-Friendly"
            level: 3
          text:
            content: "Perfect for LLM-driven content generation. Clear hierarchical structure."

        - icon:
            src: "/icons/puzzle.svg"
            alt: "Template agnostic"
          heading:
            text: "Template Agnostic"
            level: 3
          text:
            content: "Works with any templating engine. Separate content from presentation."

        - icon:
            src: "/icons/code.svg"
            alt: "Clean syntax"
          heading:
            text: "Clean Syntax"
            level: 3
          text:
            content: "YAML-based format that's intuitive for humans and machines alike."

        - icon:
            src: "/icons/extend.svg"
            alt: "Extensible"
          heading:
            text: "Extensible"
            level: 3
          text:
            content: "Define custom types with schemas. Build reusable component libraries."

        - icon:
            src: "/icons/shield.svg"
            alt: "Type safe"
          heading:
            text: "Type Safe"
            level: 3
          text:
            content: "Built-in validation ensures content quality and catches errors early."

    # CTA Section
    - type: cta
      heading:
        text: "Ready to Transform Your Workflow?"
        level: 2
      text:
        content: "Join thousands of developers building faster with FastWeb."
      actions:
        - type: button
          label: "Start Free Trial"
          href: "/signup"
          variant: "primary"
      css:
        class: "cta-dark"
        style: "background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"

    # Footer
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
          href: "https://github.com/fastweb"
          label: "GitHub"
        - type: link
          href: "https://twitter.com/fastweb"
          label: "Twitter"

      copyright: "© ${currentYear} FastWeb. All rights reserved."
```

---

## Example 2: Multi-file with Imports

Demonstrates component reuse and imports.

**File**: `components/shared.fwc`

```yaml
components:
  - id: site-header
    type: header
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

  - id: site-footer
    type: footer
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

      - heading:
          text: "Resources"
        links:
          - type: link
            href: "/docs"
            label: "Documentation"
          - type: link
            href: "/blog"
            label: "Blog"

      - heading:
          text: "Company"
        links:
          - type: link
            href: "/about"
            label: "About"
          - type: link
            href: "/contact"
            label: "Contact"

    social:
      - type: link
        href: "https://github.com/fastweb"
        label: "GitHub"
      - type: link
        href: "https://twitter.com/fastweb"
        label: "Twitter"

    copyright: "© ${runtime.year} FastWeb. All rights reserved."

  - id: primary-cta
    type: button
    label: "Get Started Free"
    href: "/signup"
    variant: "primary"
    css:
      class: "cta-button"
```

**File**: `content/about.fwc`

```yaml
page:
  type: "about"

  imports:
    - path: "../components/shared.fwc"
      namespace: "shared"

  meta:
    title: "About FastWeb"
    description: "Learn about FastWeb and our mission"

  sections:
    - ref: shared.site-header

    - type: hero
      variant: "simple"
      heading:
        text: "Our Mission"
        level: 1
      text:
        content: "We're building the future of content-first web development."

    - type: section
      css:
        class: "container"
      content:
        - type: heading
          text: "Our Story"
          level: 2

        - type: text
          content: |
            FastWeb was born out of frustration with existing content management systems.
            We wanted something that was simple, fast, and worked well with modern
            development workflows.

        - type: text
          content: |
            Today, FastWeb powers thousands of websites, from personal blogs to
            enterprise marketing sites.

    - type: cta
      heading:
        text: "Join Us"
        level: 2
      text:
        content: "Start building better websites today."
      actions:
        - ref: shared.primary-cta

    - ref: shared.site-footer
```

---

## Example 3: E-commerce Product Page

Using custom types for product display.

**File**: `schema/product-types.fwc`

```yaml
types:
  - name: "product-gallery"
    description: "Product image gallery with thumbnails"
    properties:
      images:
        type: array
        required: true
        items:
          type: image
        min: 1
    children:
      allowed: false
    css:
      allowed: true

  - name: "product-info"
    description: "Product details and pricing"
    properties:
      name:
        type: string
        required: true
      price:
        type: number
        required: true
      salePrice:
        type: number
        required: false
      description:
        type: text
        required: true
      features:
        type: list
        required: false
      inStock:
        type: boolean
        required: true
        default: true
    children:
      allowed: false

  - name: "product-reviews"
    description: "Customer reviews section"
    properties:
      heading:
        type: heading
        required: false
      averageRating:
        type: number
        required: true
        min: 0
        max: 5
      reviewCount:
        type: number
        required: true
        min: 0
    children:
      allowed: true
      types: ["review-card"]
```

**File**: `content/products/premium-widget.fwc`

```yaml
page:
  type: "product"

  imports:
    - path: "../../schema/product-types.fwc"
    - path: "../../components/shared.fwc"
      namespace: "shared"

  data:
    - source: "data/products/premium-widget.json"
      namespace: "product"

  meta:
    title: "${product.name} - FastWeb Store"
    description: "${product.description}"

  sections:
    - ref: shared.site-header

    - type: section
      css:
        class: "product-page container"
      content:
        - type: div
          css:
            class: "product-grid"
          content:
            # Product Gallery
            - type: product-gallery
              images:
                - src: "/products/premium-widget-1.jpg"
                  alt: "Premium Widget - Front view"
                - src: "/products/premium-widget-2.jpg"
                  alt: "Premium Widget - Side view"
                - src: "/products/premium-widget-3.jpg"
                  alt: "Premium Widget - Detail view"

            # Product Info
            - type: product-info
              name: "${product.name}"
              price: ${product.price}
              salePrice: ${product.salePrice}
              description:
                content: "${product.description}"
                format: "markdown"
              features:
                items:
                  - "Premium materials"
                  - "Lifetime warranty"
                  - "Free shipping"
                  - "30-day returns"
              inStock: ${product.inStock}

        # Add to Cart Section
        - type: section
          css:
            class: "add-to-cart-section"
          content:
            - type: button
              label: "Add to Cart"
              action: "addToCart"
              variant: "primary"
              css:
                class: "btn-large"

            - type: button
              label: "Add to Wishlist"
              action: "addToWishlist"
              variant: "secondary"

        # Product Reviews
        - type: product-reviews
          heading:
            text: "Customer Reviews"
            level: 2
          averageRating: 4.8
          reviewCount: 127
          children:
            - type: review-card
              author: "Jane Doe"
              rating: 5
              date: "2025-01-15"
              title: "Excellent product!"
              content: "This widget exceeded my expectations. Highly recommend!"

            - type: review-card
              author: "John Smith"
              rating: 4
              date: "2025-01-10"
              title: "Great value"
              content: "Good quality for the price. Would buy again."

    - ref: shared.site-footer
```

---

## Example 4: Blog with External Data

Blog post using external data sources.

**File**: `data/posts/my-first-post.json`

```json
{
  "title": "Getting Started with FastWeb",
  "excerpt": "Learn how to build your first website with FastWeb Content",
  "author": {
    "name": "Alice Johnson",
    "avatar": "/authors/alice.jpg",
    "bio": "Content strategist and web developer"
  },
  "publishedDate": "2025-01-20",
  "category": "technology",
  "tags": ["tutorial", "getting-started", "fastweb"]
}
```

**File**: `content/blog/my-first-post.fwc`

```yaml
page:
  type: "blog-post"

  imports:
    - path: "../../components/shared.fwc"
      namespace: "shared"

  data:
    - source: "../../data/posts/my-first-post.json"
      namespace: "post"

  meta:
    title: "${post.title}"
    description: "${post.excerpt}"
    author: "${post.author.name}"

  sections:
    - ref: shared.site-header

    # Article Header
    - type: section
      css:
        class: "article-header"
      content:
        - type: heading
          text: "${post.title}"
          level: 1

        - type: text
          content: "${post.excerpt}"
          css:
            class: "lead-text"

        - type: div
          css:
            class: "post-meta"
          content:
            - type: image
              src: "${post.author.avatar}"
              alt: "${post.author.name}"
              width: 48
              height: 48
              css:
                class: "author-avatar"

            - type: div
              content:
                - type: text
                  content: "By ${post.author.name}"
                  css:
                    class: "author-name"

                - type: text
                  content: "${post.publishedDate} · ${post.category}"
                  css:
                    class: "post-date"

    # Article Content
    - type: section
      css:
        class: "article-content"
      content:
        - type: heading
          text: "Introduction"
          level: 2

        - type: text
          content: |
            Welcome to FastWeb! In this tutorial, we'll walk through creating
            your first website using the FastWeb Content format.
          format: "markdown"

        - type: heading
          text: "What You'll Learn"
          level: 2

        - type: list
          ordered: true
          items:
            - "Setting up your first .fwc file"
            - "Understanding the basic structure"
            - "Creating reusable components"
            - "Building a complete landing page"

        - type: heading
          text: "Prerequisites"
          level: 2

        - type: text
          content: |
            Before we begin, make sure you have:
          format: "markdown"

        - type: list
          items:
            - "Basic understanding of YAML"
            - "A text editor"
            - "Node.js installed (optional)"

        - type: heading
          text: "Your First .fwc File"
          level: 2

        - type: text
          content: |
            Let's create a simple page. Create a file called `home.fwc`:

        - type: text
          content: |
            ```yaml
            page:
              type: "landing"

              sections:
                - type: hero
                  heading:
                    text: "Hello FastWeb!"
                    level: 1
            ```
          format: "markdown"

        - type: heading
          text: "Next Steps"
          level: 2

        - type: text
          content: |
            Congratulations! You've created your first FastWeb content file.
            Check out the documentation to learn more advanced features.

    # Author Bio
    - type: section
      css:
        class: "author-bio"
      content:
        - type: heading
          text: "About the Author"
          level: 3

        - type: div
          css:
            class: "author-card"
          content:
            - type: image
              src: "${post.author.avatar}"
              alt: "${post.author.name}"
              width: 80
              height: 80

            - type: div
              content:
                - type: heading
                  text: "${post.author.name}"
                  level: 4

                - type: text
                  content: "${post.author.bio}"

    # Tags
    - type: section
      css:
        class: "post-tags"
      content:
        - type: text
          content: "Tags:"
          css:
            class: "tags-label"

        - type: div
          css:
            class: "tag-list"
          content:
            - type: link
              href: "/blog/tag/tutorial"
              label: "tutorial"
              css:
                class: "tag"

            - type: link
              href: "/blog/tag/getting-started"
              label: "getting-started"
              css:
                class: "tag"

            - type: link
              href: "/blog/tag/fastweb"
              label: "fastweb"
              css:
                class: "tag"

    - ref: shared.site-footer
```

---

## Example 5: Form with Validation

Contact form with multiple input types.

**File**: `content/contact.fwc`

```yaml
page:
  type: "contact"

  imports:
    - path: "../components/shared.fwc"
      namespace: "shared"

  meta:
    title: "Contact Us - FastWeb"
    description: "Get in touch with the FastWeb team"

  sections:
    - ref: shared.site-header

    - type: section
      css:
        class: "contact-page container"
      content:
        - type: heading
          text: "Get in Touch"
          level: 1

        - type: text
          content: "Have a question or want to learn more? We'd love to hear from you."

        - type: div
          css:
            class: "contact-grid"
          content:
            # Contact Form
            - type: form
              action: "/api/contact"
              method: "POST"
              css:
                class: "contact-form"
              fields:
                - type: input
                  name: "name"
                  label: "Name"
                  inputType: "text"
                  placeholder: "Your name"
                  required: true

                - type: input
                  name: "email"
                  label: "Email"
                  inputType: "email"
                  placeholder: "your.email@example.com"
                  required: true

                - type: input
                  name: "company"
                  label: "Company"
                  inputType: "text"
                  placeholder: "Your company (optional)"
                  required: false

                - type: select
                  name: "subject"
                  label: "Subject"
                  required: true
                  options:
                    - label: "General Inquiry"
                      value: "general"
                    - label: "Technical Support"
                      value: "support"
                    - label: "Sales"
                      value: "sales"
                    - label: "Partnership"
                      value: "partnership"

                - type: textarea
                  name: "message"
                  label: "Message"
                  placeholder: "Tell us more about your inquiry..."
                  rows: 6
                  required: true
                  maxlength: 1000

                - type: input
                  name: "newsletter"
                  inputType: "checkbox"
                  label: "Subscribe to our newsletter"

                - type: button
                  label: "Send Message"
                  type: "submit"
                  variant: "primary"
                  css:
                    class: "btn-large"

            # Contact Info
            - type: div
              css:
                class: "contact-info"
              content:
                - type: heading
                  text: "Other Ways to Reach Us"
                  level: 2

                - type: div
                  css:
                    class: "info-item"
                  content:
                    - type: heading
                      text: "Email"
                      level: 3
                    - type: link
                      href: "mailto:hello@fastweb.com"
                      label: "hello@fastweb.com"

                - type: div
                  css:
                    class: "info-item"
                  content:
                    - type: heading
                      text: "Phone"
                      level: 3
                    - type: text
                      content: "+1 (555) 123-4567"

                - type: div
                  css:
                    class: "info-item"
                  content:
                    - type: heading
                      text: "Office"
                      level: 3
                    - type: text
                      content: |
                        123 Web Street
                        San Francisco, CA 94105
                        United States

    - ref: shared.site-footer
```

---

## Example 6: Reference Overrides

Demonstrating component reuse with overrides.

**File**: `content/pricing.fwc`

```yaml
page:
  type: "pricing"

  imports:
    - path: "../components/shared.fwc"
      namespace: "shared"

  meta:
    title: "Pricing - FastWeb"
    description: "Simple, transparent pricing for FastWeb"

  components:
    # Define base pricing card
    - id: pricing-card-base
      type: section
      css:
        class: "pricing-card"
      content:
        - type: heading
          text: "${plan.name}"
          level: 3
          css:
            class: "plan-name"

        - type: div
          css:
            class: "plan-price"
          content:
            - type: heading
              text: "${plan.price}"
              level: 2

            - type: text
              content: "per month"

        - type: list
          items: ${plan.features}
          css:
            class: "feature-list"

        - type: button
          label: "${plan.ctaLabel}"
          href: "${plan.ctaUrl}"
          variant: "${plan.ctaVariant}"

  sections:
    - ref: shared.site-header

    - type: section
      css:
        class: "pricing-page"
      content:
        - type: heading
          text: "Simple, Transparent Pricing"
          level: 1
          css:
            class: "text-center"

        - type: text
          content: "Choose the plan that's right for you"
          css:
            class: "text-center lead"

        - type: div
          css:
            class: "pricing-grid"
          content:
            # Starter Plan
            - ref: pricing-card-base
              override:
                css:
                  class: "pricing-card"
                content:
                  - type: heading
                    text: "Starter"
                    level: 3

                  - type: div
                    css:
                      class: "plan-price"
                    content:
                      - type: heading
                        text: "$9"
                        level: 2
                      - type: text
                        content: "per month"

                  - type: list
                    items:
                      - "Up to 10 pages"
                      - "Basic templates"
                      - "Email support"
                      - "Community access"

                  - type: button
                    label: "Start Free Trial"
                    href: "/signup?plan=starter"
                    variant: "secondary"

            # Pro Plan (Featured)
            - ref: pricing-card-base
              override:
                css:
                  class: "pricing-card featured"
                content:
                  - type: div
                    css:
                      class: "featured-badge"
                    content:
                      - type: text
                        content: "Most Popular"

                  - type: heading
                    text: "Professional"
                    level: 3

                  - type: div
                    css:
                      class: "plan-price"
                    content:
                      - type: heading
                        text: "$29"
                        level: 2
                      - type: text
                        content: "per month"

                  - type: list
                    items:
                      - "Unlimited pages"
                      - "Premium templates"
                      - "Priority support"
                      - "Custom domain"
                      - "Advanced analytics"

                  - type: button
                    label: "Start Free Trial"
                    href: "/signup?plan=pro"
                    variant: "primary"

            # Enterprise Plan
            - ref: pricing-card-base
              override:
                css:
                  class: "pricing-card"
                content:
                  - type: heading
                    text: "Enterprise"
                    level: 3

                  - type: div
                    css:
                      class: "plan-price"
                    content:
                      - type: heading
                        text: "Custom"
                        level: 2
                      - type: text
                        content: "contact sales"

                  - type: list
                    items:
                      - "Everything in Pro"
                      - "Dedicated support"
                      - "SLA guarantee"
                      - "Custom integrations"
                      - "Team training"

                  - type: button
                    label: "Contact Sales"
                    href: "/contact?plan=enterprise"
                    variant: "secondary"

    - ref: shared.site-footer
```

---

## Example 7: Runtime Variables

Using runtime and external application data.

**File**: `content/dashboard.fwc`

```yaml
page:
  type: "dashboard"

  data:
    # External app data
    - source: "extern:app"
      namespace: "app"
      exports:
        - "user"
        - "stats"
        - "notifications"

  meta:
    title: "Dashboard - ${app.user.name}"

  sections:
    # Dashboard Header
    - type: header
      logo:
        src: "/logo.svg"
        alt: "FastWeb"
      nav:
        - type: link
          href: "/dashboard"
          label: "Dashboard"
        - type: link
          href: "/projects"
          label: "Projects"
        - type: link
          href: "/settings"
          label: "Settings"
      actions:
        - type: div
          css:
            class: "user-menu"
          content:
            - type: image
              src: "${app.user.avatar}"
              alt: "${app.user.name}"
              width: 40
              height: 40
              css:
                class: "avatar"

            - type: text
              content: "${app.user.name}"

    # Welcome Section
    - type: section
      css:
        class: "dashboard-welcome"
      content:
        - type: heading
          text: "Welcome back, ${app.user.firstName}!"
          level: 1

        - type: text
          content: "Here's what's happening with your projects today."

    # Stats Grid
    - type: div
      css:
        class: "stats-grid"
      content:
        - type: div
          css:
            class: "stat-card"
          content:
            - type: heading
              text: "${app.stats.totalProjects}"
              level: 2

            - type: text
              content: "Total Projects"

        - type: div
          css:
            class: "stat-card"
          content:
            - type: heading
              text: "${app.stats.activeProjects}"
              level: 2

            - type: text
              content: "Active Projects"

        - type: div
          css:
            class: "stat-card"
          content:
            - type: heading
              text: "${app.stats.totalPages}"
              level: 2

            - type: text
              content: "Pages Created"

        - type: div
          css:
            class: "stat-card"
          content:
            - type: heading
              text: "${app.stats.buildTime}"
              level: 2

            - type: text
              content: "Avg Build Time"

    # Notifications
    - type: section
      css:
        class: "notifications-section"
      content:
        - type: heading
          text: "Recent Notifications"
          level: 2

        - type: text
          content: "You have ${app.notifications.length} new notifications"
          css:
            class: "notification-count"

    # Current Time/Date
    - type: section
      css:
        class: "info-bar"
      content:
        - type: text
          content: "Current date: ${runtime.date}"

        - type: text
          content: "Current year: ${runtime.year}"

        - type: text
          content: "Locale: ${runtime.locale}"

        - type: text
          content: "Environment: ${env.NODE_ENV}"
```

---

## Common Patterns Summary

### Pattern 1: Reusable Components
```yaml
components:
  - id: my-component
    # definition

sections:
  - ref: my-component
```

### Pattern 2: Component Overrides
```yaml
- ref: base-component
  override:
    property: "new value"
```

### Pattern 3: External Data
```yaml
data:
  - source: "data/content.json"
    namespace: "data"

sections:
  - text: "${data.value}"
```

### Pattern 4: Runtime Variables
```yaml
variables:
  year: ${runtime.year}
  env: ${env.NODE_ENV}
```

### Pattern 5: Multi-file Organization
```yaml
imports:
  - path: "components/shared.fwc"
    namespace: "shared"

sections:
  - ref: shared.header
```

### Pattern 6: Custom Types
```yaml
types:
  - name: "custom-type"
    properties:
      # schema

sections:
  - type: custom-type
    # usage
```

---

**End of Examples**
