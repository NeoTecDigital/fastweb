# FastWeb Content Parser Specification

Implementation guide for building a `.fwc` parser and interpreter.

---

## 1. Introduction

This document specifies how to implement a compliant FastWeb Content (`.fwc`) parser. The parser is responsible for:

1. **Parsing** `.fwc` files into an Abstract Syntax Tree (AST)
2. **Validating** content against schemas and built-in types
3. **Resolving** imports, references, and variables
4. **Optimizing** build-time variable resolution
5. **Outputting** normalized data for template engines

---

## 2. Parser Architecture

### 2.1 Processing Pipeline

```
.fwc file(s)
    ↓
┌─────────────────┐
│  YAML Parser    │  Parse YAML syntax
└─────────────────┘
    ↓
┌─────────────────┐
│  AST Builder    │  Build Abstract Syntax Tree
└─────────────────┘
    ↓
┌─────────────────┐
│ Import Resolver │  Resolve imports and merge
└─────────────────┘
    ↓
┌─────────────────┐
│ Schema Loader   │  Load and validate schemas
└─────────────────┘
    ↓
┌─────────────────┐
│   Validator     │  Validate content against schemas
└─────────────────┘
    ↓
┌─────────────────┐
│ Ref Resolver    │  Resolve component references
└─────────────────┘
    ↓
┌─────────────────┐
│ Var Resolver    │  Resolve variables (build-time)
└─────────────────┘
    ↓
┌─────────────────┐
│  Normalizer     │  Normalize output format
└─────────────────┘
    ↓
Output (JSON/AST)
```

### 2.2 Core Modules

**Required modules**:
1. **YAMLParser**: Parse YAML into JavaScript objects
2. **ASTBuilder**: Build typed AST from parsed YAML
3. **ImportResolver**: Handle file imports and namespacing
4. **SchemaLoader**: Load and validate type schemas
5. **TypeValidator**: Validate content against schemas
6. **ReferenceResolver**: Resolve component refs with overrides
7. **VariableResolver**: Resolve variables at build/runtime
8. **Normalizer**: Output standardized format

---

## 3. Abstract Syntax Tree (AST)

### 3.1 AST Node Types

Every AST node has this base structure:

```typescript
interface ASTNode {
  type: string;              // Node type
  meta?: {
    line?: number;           // Source line number
    column?: number;         // Source column number
    file?: string;           // Source file path
  };
  css?: CSSProperties;       // CSS properties
  [key: string]: any;        // Type-specific properties
}

interface CSSProperties {
  id?: string;
  class?: string | string[];
  style?: string;
}
```

### 3.2 Root Node

```typescript
interface PageNode extends ASTNode {
  type: "page";
  pageType?: string;         // page.type value
  meta?: PageMeta;
  imports?: ImportNode[];
  variables?: Record<string, any>;
  data?: DataSourceNode[];
  components?: ComponentNode[];
  sections: ContentNode[];
}

interface PageMeta {
  title?: string;
  description?: string;
  keywords?: string[];
  author?: string;
  [key: string]: any;
}
```

### 3.3 Import Node

```typescript
interface ImportNode extends ASTNode {
  type: "import";
  path: string;              // File path
  namespace?: string;        // Optional namespace
  lazy?: boolean;            // Lazy load flag
  resolved?: PageNode;       // Resolved imported content
}
```

### 3.4 Data Source Node

```typescript
interface DataSourceNode extends ASTNode {
  type: "data";
  source: string;            // File path or "extern:*"
  namespace?: string;        // Namespace for data
  exports?: string[];        // Exported keys (for extern)
  resolved?: any;            // Resolved data
}
```

### 3.5 Component Node

```typescript
interface ComponentNode extends ASTNode {
  type: "component";
  id: string;                // Component identifier
  componentType: string;     // Actual component type
  properties: Record<string, any>;
  children?: ContentNode[];
}
```

### 3.6 Content Nodes

```typescript
interface ContentNode extends ASTNode {
  type: string;              // Content type (text, heading, etc.)
  properties: Record<string, any>;
  children?: ContentNode[];
}

interface ReferenceNode extends ASTNode {
  type: "ref";
  ref: string;               // Reference ID (with optional namespace)
  override?: Record<string, any>;
  resolved?: ComponentNode;  // Resolved component
}
```

### 3.7 Schema Node

```typescript
interface SchemaNode extends ASTNode {
  type: "schema";
  name: string;              // Type name
  description?: string;
  extends?: string;          // Base type
  properties?: Record<string, PropertySchema>;
  children?: ChildrenSchema;
  css?: CSSSchema;
  examples?: any[];
}

interface PropertySchema {
  type: string;
  required?: boolean;
  default?: any;
  description?: string;
  min?: number;
  max?: number;
  pattern?: string;
  enum?: any[];
  items?: PropertySchema;    // For arrays
  properties?: Record<string, PropertySchema>; // For objects
}

interface ChildrenSchema {
  allowed: boolean;
  types?: string[];
  min?: number;
  max?: number;
  description?: string;
}

interface CSSSchema {
  allowed?: boolean;
  required?: boolean;
  properties?: string[];
}
```

---

## 4. Parser Implementation

### 4.1 YAML Parser

**Input**: `.fwc` file content (string)
**Output**: JavaScript object

**Requirements**:
- Use standard YAML parser (e.g., `js-yaml`)
- Preserve line/column information for error reporting
- Handle multiline strings (literal `|` and folded `>`)
- Support comments

**Example**:
```typescript
import yaml from 'js-yaml';

function parseYAML(content: string, filepath: string): any {
  try {
    return yaml.load(content, {
      filename: filepath,
      // Track line numbers
      onWarning: (warning) => {
        console.warn(`YAML warning in ${filepath}:`, warning);
      }
    });
  } catch (error) {
    throw new ParseError(`YAML parse error in ${filepath}: ${error.message}`);
  }
}
```

### 4.2 AST Builder

**Input**: Parsed YAML object
**Output**: Typed AST

**Process**:
1. Validate root element (must be `page`, `components`, or `types`)
2. Build appropriate root node
3. Recursively build child nodes
4. Attach source location metadata

**Example**:
```typescript
function buildAST(parsed: any, filepath: string): PageNode {
  if (!parsed.page && !parsed.components && !parsed.types) {
    throw new ParseError('Root element must be page, components, or types');
  }

  if (parsed.page) {
    return buildPageNode(parsed.page, filepath);
  }

  // Handle components-only or types-only files
  // ...
}

function buildPageNode(page: any, filepath: string): PageNode {
  const node: PageNode = {
    type: 'page',
    pageType: page.type,
    meta: page.meta,
    imports: page.imports?.map((imp: any) => buildImportNode(imp, filepath)),
    variables: page.variables,
    data: page.data?.map((ds: any) => buildDataSourceNode(ds)),
    components: page.components?.map((comp: any) => buildComponentNode(comp)),
    sections: page.sections?.map((section: any) => buildContentNode(section)) || []
  };

  return node;
}
```

### 4.3 Import Resolver

**Input**: AST with import nodes
**Output**: AST with resolved imports

**Process**:
1. For each import node:
   - Resolve file path (relative/absolute/alias)
   - Check for circular dependencies
   - Parse and build AST for imported file
   - Attach to import node's `resolved` property
2. Merge imported components/types into appropriate namespaces
3. Build import graph for dependency tracking

**Example**:
```typescript
class ImportResolver {
  private importGraph = new Map<string, Set<string>>();
  private cache = new Map<string, PageNode>();

  async resolve(ast: PageNode, basePath: string): Promise<PageNode> {
    if (!ast.imports) return ast;

    for (const importNode of ast.imports) {
      const resolvedPath = this.resolvePath(importNode.path, basePath);

      // Check circular dependency
      if (this.hasCircularDependency(ast.meta?.file, resolvedPath)) {
        throw new ParseError(`Circular import detected: ${resolvedPath}`);
      }

      // Load and parse imported file
      importNode.resolved = await this.loadImport(resolvedPath);

      // Track dependency
      this.addDependency(ast.meta?.file, resolvedPath);
    }

    return ast;
  }

  private hasCircularDependency(from: string, to: string): boolean {
    const visited = new Set<string>();
    const stack = [to];

    while (stack.length > 0) {
      const current = stack.pop()!;
      if (current === from) return true;
      if (visited.has(current)) continue;

      visited.add(current);
      const deps = this.importGraph.get(current) || new Set();
      stack.push(...deps);
    }

    return false;
  }
}
```

### 4.4 Schema Loader

**Input**: AST with type definitions
**Output**: Schema registry

**Process**:
1. Load built-in primitive schemas
2. Load user-defined schemas from AST
3. Load schemas from imported files
4. Validate schema definitions
5. Build schema registry (Map<typeName, SchemaNode>)

**Example**:
```typescript
class SchemaLoader {
  private schemas = new Map<string, SchemaNode>();

  constructor() {
    // Load built-in primitives
    this.loadBuiltInSchemas();
  }

  private loadBuiltInSchemas() {
    // text, heading, image, etc.
    this.schemas.set('text', {
      type: 'schema',
      name: 'text',
      properties: {
        content: { type: 'string', required: true },
        format: { type: 'string', enum: ['plain', 'markdown'], default: 'plain' }
      },
      children: { allowed: false },
      css: { allowed: true }
    });

    // Add all other built-in types...
  }

  loadFromAST(ast: PageNode) {
    // Load inline type definitions
    if (ast.types) {
      for (const typeDef of ast.types) {
        this.validateAndRegister(typeDef);
      }
    }

    // Load from imports
    if (ast.imports) {
      for (const importNode of ast.imports) {
        if (importNode.resolved?.types) {
          for (const typeDef of importNode.resolved.types) {
            const name = importNode.namespace
              ? `${importNode.namespace}.${typeDef.name}`
              : typeDef.name;
            this.validateAndRegister({ ...typeDef, name });
          }
        }
      }
    }
  }

  private validateAndRegister(schema: SchemaNode) {
    // Validate schema structure
    if (!schema.name) {
      throw new ParseError('Schema must have a name');
    }

    // Check for duplicates
    if (this.schemas.has(schema.name)) {
      throw new ParseError(`Duplicate schema: ${schema.name}`);
    }

    // Validate extends (if present)
    if (schema.extends && !this.schemas.has(schema.extends)) {
      throw new ParseError(`Schema extends unknown type: ${schema.extends}`);
    }

    this.schemas.set(schema.name, schema);
  }

  getSchema(name: string): SchemaNode | undefined {
    return this.schemas.get(name);
  }
}
```

### 4.5 Type Validator

**Input**: Content AST + Schema registry
**Output**: Validated AST (or errors)

**Process**:
1. For each content node:
   - Lookup schema by type
   - Validate required properties
   - Validate property types
   - Validate constraints (min, max, pattern, enum)
   - Validate children rules
2. Report errors with line/column information

**Example**:
```typescript
class TypeValidator {
  constructor(private schemas: SchemaLoader) {}

  validate(node: ContentNode, config: ValidationConfig): ValidationResult {
    const schema = this.schemas.getSchema(node.type);

    if (!schema) {
      if (config.unknownTypes === 'error') {
        return this.error(`Unknown type: ${node.type}`, node);
      } else if (config.unknownTypes === 'warn') {
        return this.warn(`Unknown type: ${node.type}`, node);
      }
      // allow - pass through
      return { valid: true };
    }

    // Validate properties
    const propResult = this.validateProperties(node, schema, config);
    if (!propResult.valid) return propResult;

    // Validate children
    const childResult = this.validateChildren(node, schema, config);
    if (!childResult.valid) return childResult;

    return { valid: true };
  }

  private validateProperties(
    node: ContentNode,
    schema: SchemaNode,
    config: ValidationConfig
  ): ValidationResult {
    // Check required properties
    for (const [propName, propSchema] of Object.entries(schema.properties || {})) {
      if (propSchema.required && !(propName in node.properties)) {
        return this.error(
          `Missing required property '${propName}' for type '${node.type}'`,
          node
        );
      }
    }

    // Validate property types and constraints
    for (const [propName, propValue] of Object.entries(node.properties)) {
      const propSchema = schema.properties?.[propName];

      if (!propSchema) {
        if (config.unknownProps === 'error') {
          return this.error(
            `Unknown property '${propName}' for type '${node.type}'`,
            node
          );
        }
        continue;
      }

      // Type check
      const typeResult = this.validateType(propValue, propSchema, node);
      if (!typeResult.valid) return typeResult;

      // Constraint check
      const constraintResult = this.validateConstraints(propValue, propSchema, node);
      if (!constraintResult.valid) return constraintResult;
    }

    return { valid: true };
  }

  private validateType(
    value: any,
    schema: PropertySchema,
    node: ContentNode
  ): ValidationResult {
    const actualType = typeof value;
    const expectedType = schema.type;

    if (expectedType === 'number' && actualType !== 'number') {
      return this.error(
        `Expected number, got ${actualType}`,
        node
      );
    }

    if (expectedType === 'string' && actualType !== 'string') {
      return this.error(
        `Expected string, got ${actualType}`,
        node
      );
    }

    if (expectedType === 'boolean' && actualType !== 'boolean') {
      return this.error(
        `Expected boolean, got ${actualType}`,
        node
      );
    }

    if (expectedType === 'array' && !Array.isArray(value)) {
      return this.error(
        `Expected array, got ${actualType}`,
        node
      );
    }

    if (expectedType === 'object' && (actualType !== 'object' || Array.isArray(value))) {
      return this.error(
        `Expected object, got ${actualType}`,
        node
      );
    }

    return { valid: true };
  }

  private validateConstraints(
    value: any,
    schema: PropertySchema,
    node: ContentNode
  ): ValidationResult {
    // Min/Max for numbers
    if (typeof value === 'number') {
      if (schema.min !== undefined && value < schema.min) {
        return this.error(
          `Value ${value} is less than minimum ${schema.min}`,
          node
        );
      }
      if (schema.max !== undefined && value > schema.max) {
        return this.error(
          `Value ${value} exceeds maximum ${schema.max}`,
          node
        );
      }
    }

    // Min/Max for strings (length)
    if (typeof value === 'string') {
      if (schema.min !== undefined && value.length < schema.min) {
        return this.error(
          `String length ${value.length} is less than minimum ${schema.min}`,
          node
        );
      }
      if (schema.max !== undefined && value.length > schema.max) {
        return this.error(
          `String length ${value.length} exceeds maximum ${schema.max}`,
          node
        );
      }
    }

    // Pattern for strings
    if (typeof value === 'string' && schema.pattern) {
      const regex = new RegExp(schema.pattern);
      if (!regex.test(value)) {
        return this.error(
          `Value does not match pattern ${schema.pattern}`,
          node
        );
      }
    }

    // Enum
    if (schema.enum && !schema.enum.includes(value)) {
      return this.error(
        `Value '${value}' not in enum [${schema.enum.join(', ')}]`,
        node
      );
    }

    return { valid: true };
  }
}
```

### 4.6 Reference Resolver

**Input**: AST with reference nodes
**Output**: AST with resolved references

**Process**:
1. Build component registry (Map<id, ComponentNode>)
2. For each reference node:
   - Lookup component by ID (with namespace support)
   - Clone component node
   - Apply overrides (shallow merge)
   - Replace reference node with resolved component

**Example**:
```typescript
class ReferenceResolver {
  private components = new Map<string, ComponentNode>();

  resolve(ast: PageNode): PageNode {
    // Build component registry
    this.buildComponentRegistry(ast);

    // Resolve references in sections
    ast.sections = ast.sections.map(section =>
      this.resolveNode(section)
    );

    return ast;
  }

  private buildComponentRegistry(ast: PageNode) {
    // Local components
    if (ast.components) {
      for (const comp of ast.components) {
        this.components.set(comp.id, comp);
      }
    }

    // Imported components
    if (ast.imports) {
      for (const importNode of ast.imports) {
        if (importNode.resolved?.components) {
          for (const comp of importNode.resolved.components) {
            const id = importNode.namespace
              ? `${importNode.namespace}.${comp.id}`
              : comp.id;
            this.components.set(id, comp);
          }
        }
      }
    }
  }

  private resolveNode(node: ContentNode | ReferenceNode): ContentNode {
    if (node.type === 'ref') {
      return this.resolveReference(node as ReferenceNode);
    }

    // Recursively resolve children
    if (node.children) {
      node.children = node.children.map(child => this.resolveNode(child));
    }

    return node;
  }

  private resolveReference(refNode: ReferenceNode): ContentNode {
    const component = this.components.get(refNode.ref);

    if (!component) {
      throw new ParseError(`Unresolved reference: ${refNode.ref}`);
    }

    // Clone component
    const resolved = JSON.parse(JSON.stringify(component));

    // Apply overrides (shallow merge)
    if (refNode.override) {
      Object.assign(resolved.properties, refNode.override);
    }

    return resolved;
  }
}
```

### 4.7 Variable Resolver

**Input**: AST with variable expressions
**Output**: AST with resolved variables

**Process**:
1. Build variable context (page variables + data sources + runtime)
2. Identify variable expressions (`${...}`)
3. Resolve build-time variables (static values, runtime.year, etc.)
4. Mark runtime variables for later resolution
5. Replace expressions with resolved values or runtime markers

**Example**:
```typescript
class VariableResolver {
  private context: Record<string, any> = {};

  constructor(private ast: PageNode) {
    this.buildContext();
  }

  private buildContext() {
    // Page-level variables
    if (this.ast.variables) {
      Object.assign(this.context, this.ast.variables);
    }

    // Runtime variables
    this.context.runtime = {
      year: new Date().getFullYear(),
      date: new Date().toISOString().split('T')[0],
      // ... other runtime values
    };

    // Environment variables
    this.context.env = process.env;

    // Data sources (build-time only)
    if (this.ast.data) {
      for (const dataSource of this.ast.data) {
        if (dataSource.source.startsWith('extern:')) {
          // Mark as runtime
          this.context[dataSource.namespace || 'data'] = {
            __runtime: true,
            source: dataSource.source
          };
        } else {
          // Load file
          const data = this.loadDataSource(dataSource.source);
          this.context[dataSource.namespace || 'data'] = data;
        }
      }
    }
  }

  resolve(node: any): any {
    if (typeof node === 'string') {
      return this.resolveString(node);
    }

    if (Array.isArray(node)) {
      return node.map(item => this.resolve(item));
    }

    if (typeof node === 'object' && node !== null) {
      const resolved: any = {};
      for (const [key, value] of Object.entries(node)) {
        resolved[key] = this.resolve(value);
      }
      return resolved;
    }

    return node;
  }

  private resolveString(str: string): any {
    const varPattern = /\$\{([^}]+)\}/g;

    // Check if entire string is a single variable
    const singleVarMatch = str.match(/^\$\{([^}]+)\}$/);
    if (singleVarMatch) {
      return this.resolveExpression(singleVarMatch[1]);
    }

    // Replace inline variables
    return str.replace(varPattern, (match, expr) => {
      const value = this.resolveExpression(expr);
      return value !== undefined ? String(value) : match;
    });
  }

  private resolveExpression(expr: string): any {
    const parts = expr.split('.');
    let current = this.context;

    for (const part of parts) {
      if (current?.__runtime) {
        // Cannot resolve at build time
        return { __runtime: true, expr };
      }
      current = current?.[part];
    }

    return current;
  }
}
```

---

## 5. Output Format

### 5.1 Normalized Output

The parser should output a normalized format suitable for template engines:

```typescript
interface ParserOutput {
  ast: PageNode;                    // Full AST
  meta: PageMeta;                   // Page metadata
  components: ComponentNode[];      // All components (flattened)
  sections: NormalizedSection[];    // Normalized sections
  variables: Record<string, any>;   // Resolved variables
  runtimeVariables: string[];       // Variables requiring runtime resolution
  errors: ParseError[];             // Validation errors
  warnings: ParseWarning[];         // Validation warnings
}

interface NormalizedSection {
  type: string;
  id?: string;
  css?: CSSProperties;
  props: Record<string, any>;
  children?: NormalizedSection[];
}
```

### 5.2 Example Output

```json
{
  "meta": {
    "title": "Welcome to FastWeb",
    "description": "Build websites faster"
  },
  "sections": [
    {
      "type": "hero",
      "id": "main-hero",
      "css": {
        "class": ["hero-gradient"]
      },
      "props": {
        "heading": {
          "text": "Welcome to FastWeb",
          "level": 1
        },
        "actions": [
          {
            "type": "button",
            "props": {
              "label": "Get Started",
              "href": "/signup",
              "variant": "primary"
            }
          }
        ]
      }
    }
  ],
  "variables": {
    "companyName": "FastWeb",
    "year": 2025
  },
  "runtimeVariables": ["app.user.name"],
  "errors": [],
  "warnings": []
}
```

---

## 6. Error Handling

### 6.1 Error Types

```typescript
class ParseError extends Error {
  constructor(
    message: string,
    public file?: string,
    public line?: number,
    public column?: number
  ) {
    super(message);
  }

  toString(): string {
    const location = this.file
      ? `${this.file}:${this.line}:${this.column}`
      : 'unknown';
    return `[ParseError] ${location} - ${this.message}`;
  }
}

class ValidationError extends ParseError {}
class SchemaError extends ParseError {}
class ReferenceError extends ParseError {}
```

### 6.2 Error Messages

Errors should be clear and actionable:

```
✅ Good:
"Missing required property 'author' for type 'testimonial' at home.fwc:42:5
 Required properties: quote, author"

❌ Bad:
"Validation failed"
```

### 6.3 Error Recovery

Parser should attempt to continue after non-fatal errors:

```typescript
class Parser {
  private errors: ParseError[] = [];
  private warnings: ParseWarning[] = [];

  parse(content: string, config: ParserConfig): ParserOutput {
    try {
      // ... parsing logic
    } catch (error) {
      if (config.failFast) {
        throw error;
      } else {
        this.errors.push(error);
        // Continue with partial AST
      }
    }

    return {
      ast,
      errors: this.errors,
      warnings: this.warnings
    };
  }
}
```

---

## 7. Performance Optimization

### 7.1 Caching

```typescript
class Parser {
  private fileCache = new Map<string, PageNode>();
  private schemaCache = new Map<string, SchemaNode>();

  async parseFile(filepath: string): Promise<PageNode> {
    // Check cache
    if (this.fileCache.has(filepath)) {
      return this.fileCache.get(filepath)!;
    }

    // Parse and cache
    const content = await fs.readFile(filepath, 'utf-8');
    const ast = this.parse(content, filepath);
    this.fileCache.set(filepath, ast);

    return ast;
  }
}
```

### 7.2 Lazy Imports

```typescript
class ImportResolver {
  async resolve(importNode: ImportNode): Promise<void> {
    if (importNode.lazy) {
      // Don't resolve now, mark for lazy loading
      importNode.resolved = { __lazy: true, path: importNode.path };
    } else {
      // Resolve immediately
      importNode.resolved = await this.loadImport(importNode.path);
    }
  }
}
```

### 7.3 Incremental Parsing

For build tools with watch mode:

```typescript
class IncrementalParser {
  private dependencyGraph = new Map<string, Set<string>>();

  async reparse(changedFile: string): Promise<Set<string>> {
    // Find all files that import the changed file
    const affected = new Set<string>([changedFile]);

    for (const [file, deps] of this.dependencyGraph.entries()) {
      if (deps.has(changedFile)) {
        affected.add(file);
      }
    }

    // Reparse only affected files
    for (const file of affected) {
      await this.parseFile(file);
    }

    return affected;
  }
}
```

---

## 8. Vite Integration

### 8.1 Vite Plugin Structure

```typescript
import { Plugin } from 'vite';

export function fwcPlugin(options: FWCPluginOptions = {}): Plugin {
  const parser = new Parser(options.parserConfig);

  return {
    name: 'vite-plugin-fwc',

    async load(id: string) {
      if (!id.endsWith('.fwc')) return null;

      const content = await fs.readFile(id, 'utf-8');
      const output = parser.parse(content, id);

      // Return as ES module
      return {
        code: `export default ${JSON.stringify(output)}`,
        map: null
      };
    },

    async handleHotUpdate({ file, server }) {
      if (!file.endsWith('.fwc')) return;

      // Reparse and notify clients
      const output = await parser.parseFile(file);
      server.ws.send({
        type: 'custom',
        event: 'fwc-update',
        data: output
      });
    }
  };
}
```

### 8.2 Usage in Vite

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { fwcPlugin } from 'vite-plugin-fwc';

export default defineConfig({
  plugins: [
    fwcPlugin({
      parserConfig: {
        validation: {
          mode: 'strict'
        }
      }
    })
  ]
});
```

```typescript
// In application code
import homeContent from './content/home.fwc';

// homeContent is parsed JSON
console.log(homeContent.sections);
```

---

## 9. Testing Requirements

### 9.1 Unit Tests

Required test coverage:

1. **YAML Parsing**
   - Valid YAML
   - Invalid YAML
   - Edge cases (multiline, comments, etc.)

2. **AST Building**
   - All node types
   - Nested structures
   - Edge cases

3. **Import Resolution**
   - Relative paths
   - Absolute paths
   - Circular dependencies
   - Missing files

4. **Schema Validation**
   - Required properties
   - Type checking
   - Constraints
   - Children rules

5. **Reference Resolution**
   - Simple refs
   - Namespaced refs
   - Overrides
   - Unresolved refs

6. **Variable Resolution**
   - Build-time variables
   - Runtime variables
   - Nested variables
   - Missing variables

### 9.2 Integration Tests

1. Full parsing pipeline
2. Multi-file projects
3. Complex schemas
4. Real-world examples

### 9.3 Performance Tests

1. Large files (1000+ sections)
2. Deep nesting (10+ levels)
3. Many imports (100+ files)
4. Cache effectiveness

---

## 10. CLI Tool

### 10.1 Commands

```bash
# Parse and validate
fwc parse content/home.fwc

# Validate with schema
fwc validate content/home.fwc --schema schema/types.fwc

# Output JSON
fwc build content/home.fwc --output dist/home.json

# Watch mode
fwc watch content/ --output dist/

# Format/lint
fwc lint content/

# Type check
fwc check content/ --strict
```

### 10.2 CLI Implementation

```typescript
#!/usr/bin/env node
import { Command } from 'commander';
import { Parser } from './parser';

const program = new Command();

program
  .name('fwc')
  .description('FastWeb Content parser CLI')
  .version('1.0.0');

program
  .command('parse <file>')
  .description('Parse a .fwc file')
  .option('-o, --output <file>', 'Output file')
  .option('--strict', 'Strict validation mode')
  .action(async (file, options) => {
    const parser = new Parser({
      validation: {
        mode: options.strict ? 'strict' : 'warn'
      }
    });

    const content = await fs.readFile(file, 'utf-8');
    const output = parser.parse(content, file);

    if (output.errors.length > 0) {
      console.error('Errors:');
      output.errors.forEach(err => console.error(err.toString()));
      process.exit(1);
    }

    if (options.output) {
      await fs.writeFile(options.output, JSON.stringify(output, null, 2));
    } else {
      console.log(JSON.stringify(output, null, 2));
    }
  });

program.parse();
```

---

## 11. Compliance Checklist

A compliant parser must:

- [ ] Parse valid `.fwc` YAML syntax
- [ ] Build typed AST from parsed content
- [ ] Resolve file imports with circular dependency detection
- [ ] Load and validate schemas (built-in + user-defined)
- [ ] Validate content against schemas
- [ ] Resolve component references with override support
- [ ] Resolve variables (build-time + runtime markers)
- [ ] Support CSS integration (id, class, style)
- [ ] Output normalized format for templates
- [ ] Provide clear, actionable error messages
- [ ] Support all built-in primitive types
- [ ] Support user-defined types via schemas
- [ ] Implement configurable validation modes
- [ ] Cache parsed files for performance
- [ ] Support incremental reparsing

---

**End of Parser Specification**
