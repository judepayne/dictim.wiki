
## Templates and Tests

Templates provide a powerful way to separate the structural aspects of a dictim diagram (shapes, containers, connections) from their visual styling (colors, borders, fonts, etc.). This separation enables:

- **Reusable styling**: Apply consistent themes across multiple diagrams
- **Dynamic styling**: Style elements based on their properties or data
- **Conditional formatting**: Apply different styles based on complex conditions
- **Template composition**: Combine multiple templates for sophisticated styling

Tests are the conditional logic that determines which elements receive which styling attributes.

## Template Fundamentals

### Function-based Templates (Clojure Library Usage)

When using dictim as a Clojure library, a template is fundamentally a function that examines each element and returns styling attributes to apply:

````clojure
(require '[dictim.tests :as t])

(def my-template
  (fn [elem]
    (cond
       (= (t/key elem) "database")     {:shape "cylinder" :style.fill "blue"}
       (= (t/element-type elem) "ctr") {:style.fill "lightgray"}
       (= (t/label elem) "API")        {:style.border "2px solid red"})))
````

**Best Practice**: Place more specific conditions first, as the function returns on the first match.

### Element Accessors

Templates use accessor functions to extract information from elements:

| Accessor | Returns | Works On |
|----------|---------|----------|
| `"key"` | Element's key/ID | Shapes, containers |
| `"keys"` | Sequence of keys | Connections |
| `"label"` | Element's label | All elements with labels |
| `"attrs"` | Current attributes map | All elements |
| `"children"` | Child elements | Containers, element collections |
| `"element-type"` | Type: "shape", "conn", "ctr", etc. | All elements |

## Data-driven Templates (CLI Usage)

For CLI usage, serialization, or configuration scenarios, templates can be expressed as data:

### Basic Syntax

````clojure
(def my-template
  [["=" "key" "database"] {:shape "cylinder" :style.fill "blue"}
   ["=" "element-type" "ctr"] {:style.fill "lightgray"}
   "else" {:style.stroke "black"}])  ; catch-all clause
````

Templates are sequences of `[test attributes]` pairs, evaluated in order.

### Testing Element Structure

#### Element Types and Keys
````clojure
;; Style all shapes
["=" "element-type" "shape"] {:style.fill "lightblue"}

;; Style specific elements by key
["=" "key" "user-service"] {:style.fill "green"}

;; Style connections
["=" "element-type" "conn"] {:style.stroke "red"}
````

#### Labels and Text Matching
````clojure
;; Exact label match
["=" "label" "Database"] {:shape "cylinder"}

;; Pattern matching with regex
["matches" "label" ".*Service$"] {:style.fill "lightgreen"}

;; Case-insensitive matching
["matches" "label" "(?i)api"] {:style.border "2px solid orange"}
````

### Testing Element Attributes

**New Feature**: You can now test for specific attribute values using `contains` and `doesnt-contain`:

````clojure
;; Elements with specific attributes
["contains" "attrs" {"shape" "person"}] {:style.fill "pink"}

;; Multiple attribute conditions
["contains" "attrs" {"shape" "person" "role" "admin"}] {:style.border "3px solid red"}

;; Elements lacking certain attributes
["doesnt-contain" "attrs" {"deprecated" "true"}] {:style.opacity "1.0"}
````

**How it works**:
- `contains`: Returns true if the element's attributes contain ALL specified key-value pairs
- `doesnt-contain`: Returns true if the element's attributes do NOT contain ALL specified key-value pairs
- Supports subset matching - extra attributes in the element don't prevent matches
- Handles elements with no attributes gracefully

#### Practical Attribute Testing Examples

````clojure
;; Style microservices differently based on their properties
[["contains" "attrs" {"type" "microservice" "language" "java"}] 
 {:style.fill "orange" :style.border "2px solid brown"}
 
 ["contains" "attrs" {"type" "microservice" "language" "python"}] 
 {:style.fill "blue" :style.border "2px solid navy"}
 
 ["contains" "attrs" {"deprecated" "true"}] 
 {:style.opacity "0.5" :style.stroke-dash "5"}
 
 ["doesnt-contain" "attrs" {"tested" "true"}] 
 {:style.border "2px dashed red"}]
````

### Complex Nested Tests

Use `"and"` and `"or"` for sophisticated conditions:

````clojure
;; Complex structural conditions
["and" 
 ["=" "element-type" "shape"]
 ["or" 
  ["=" "key" "user-service"] 
  ["=" "key" "auth-service"]]]
{:style.fill "lightgreen"}

;; Combining structure and attributes
["and"
 ["=" "element-type" "shape"]
 ["contains" "attrs" {"team" "platform"}]
 ["doesnt-contain" "attrs" {"deprecated" "true"}]]
{:style.fill "purple" :style.border "2px solid darkpurple"}
````

### Available Comparators

| Comparator | Usage | Description |
|------------|-------|-------------|
| `"="` | `["=" "key" "app1"]` | Exact equality |
| `"!="` | `["!=" "label" "ignore"]` | Not equal |
| `">"`, `"<"`, `">="`, `"<="` | `[">" "priority" 5]` | Numeric comparisons |
| `"contains"` | `["contains" "attrs" {"type" "api"}]` | Collection/map membership |
| `"doesnt-contain"` | `["doesnt-contain" "attrs" {"deprecated" "true"}]` | Absence from collection/map |
| `"matches"` | `["matches" "label" ".*API$"]` | Regular expression matching |

### Catch-All Tests (Always Succeeds)

You can create a test that always succeeds to provide default/fallback styling for elements that don't match any other conditions. This is useful for ensuring all elements receive at least some base styling.

**Three equivalent ways to specify an always-succeeding test:**

````clojure
;; Using keyword :else (recommended)
[["=" "status" "healthy"] {:style.fill "green"}
 ["=" "status" "warning"] {:style.fill "yellow"}
 ["=" "status" "error"] {:style.fill "red"}
 :else {:style.fill "gray"}]  ; Default for any other status

;; Using string "else" (also recommended)
[["=" "type" "microservice"] {:shape "rectangle"}
 ["=" "type" "database"] {:shape "cylinder"}
 "else" {:shape "circle"}]  ; Default shape

;; Using underscore "_" (alternative)
[["contains" "attrs" {"priority" "high"}] {:style.border "3px solid red"}
 ["contains" "attrs" {"priority" "medium"}] {:style.border "2px solid orange"}
 "_" {:style.border "1px solid gray"}]  ; Default border
````

**Best Practices:**

1. **Placement**: Always place the catch-all test **last** in your template sequence, since templates evaluate in order and stop at the first match
2. **Recommended syntax**: Use `:else` (keyword) or `"else"` (string) for clarity; avoid `"_"` unless you prefer brevity
3. **Use case**: Ensures consistent styling across all elements, even when new data values are introduced
4. **Debugging**: Temporarily use a catch-all with distinctive styling (e.g., bright pink) to identify elements not matching your other conditions

**Complete Example:**

````clojure
(def deployment-template
  [;; Specific environment styling
   ["contains" "attrs" {"env" "production"}]
   {:style.fill "red" :style.border "3px solid darkred"}

   ["contains" "attrs" {"env" "staging"}]
   {:style.fill "orange" :style.border "2px solid darkorange"}

   ["contains" "attrs" {"env" "development"}]
   {:style.fill "lightgreen" :style.border "1px solid green"}

   ;; Catch-all for any other environment (testing, demo, etc.)
   "else"
   {:style.fill "gray" :style.border "1px solid darkgray" :style.opacity "0.7"}])
````

This pattern is especially valuable in graphspecs where node/edge data may have unexpected or evolving values.

## Advanced Template Patterns

### Hierarchical Styling

````clojure
;; Style containers and their contents differently
[["=" "element-type" "ctr"] {:style.fill "lightgray" :style.border "1px solid gray"}
 ["and" ["=" "element-type" "shape"] ["contains" "attrs" {"container" "frontend"}]] 
 {:style.fill "lightblue"}
 ["and" ["=" "element-type" "shape"] ["contains" "attrs" {"container" "backend"}]] 
 {:style.fill "lightgreen"}]
````

### Conditional Theming

````clojure
;; Environment-based styling
[["contains" "attrs" {"env" "production"}] 
 {:style.fill "red" :style.border "3px solid darkred"}
 
 ["contains" "attrs" {"env" "staging"}] 
 {:style.fill "orange" :style.border "2px solid darkorange"}
 
 ["contains" "attrs" {"env" "development"}] 
 {:style.fill "lightgreen" :style.border "1px solid green"}]
````

### Status-based Styling

````clojure
;; Health and status indicators
[["contains" "attrs" {"status" "healthy"}] {:style.fill "lightgreen"}
 ["contains" "attrs" {"status" "warning"}] {:style.fill "yellow"}
 ["contains" "attrs" {"status" "error"}] {:style.fill "red"}
 ["contains" "attrs" {"status" "unknown"}] {:style.fill "gray"}]
````

## Template Application and Directives

### Using Templates (Clojure Library)

````clojure
(require '[dictim.template :as tmp])

;; Apply template to dictim
(tmp/apply-template dictim-data {:template my-template})

;; With directives (global styling)
(tmp/apply-template dictim-data 
  {:template my-template
   :directives {:direction "right"
                :classes {"highlight" {:style.fill "yellow"}}}})
````

### Using Templates (CLI)

````bash
# Apply template file to data
dict -i -t template.edn < data.json -o styled.svg

# Apply template to existing D2
dict -a -t template.edn existing.d2 | d2 - styled.svg

# Watch mode with templates
dict -iw data.edn -t template.edn
````

### Template Options

- `:merge?` - Whether to merge with existing attributes (default: false)
- `:new-priority?` - Which attributes take priority when merging (default: true)
- `:all-matching-clauses?` - Apply all matching clauses, not just first (default: false)

## Complete Example

````clojure
(def microservices-diagram
  '(["API Gateway" "Gateway" {:type "gateway" :team "platform"}]
    ["User Service" "Users" {:type "microservice" :language "java" :team "user-mgmt"}]
    ["Order Service" "Orders" {:type "microservice" :language "python" :team "commerce"}]
    ["Legacy DB" "Database" {:type "database" :deprecated "true"}]
    ["API Gateway" "->" "User Service" "authenticates"]
    ["API Gateway" "->" "Order Service" "routes requests"]))

(def microservices-template
  [;; Gateway styling
   ["contains" "attrs" {"type" "gateway"}] 
   {:shape "diamond" :style.fill "purple" :style.border "2px solid darkpurple"}
   
   ;; Language-specific service styling
   ["contains" "attrs" {"type" "microservice" "language" "java"}] 
   {:style.fill "orange" :style.border "2px solid darkorange"}
   
   ["contains" "attrs" {"type" "microservice" "language" "python"}] 
   {:style.fill "blue" :style.border "2px solid darkblue"}
   
   ;; Database styling
   ["contains" "attrs" {"type" "database"}] 
   {:shape "cylinder" :style.fill "lightblue"}
   
   ;; Deprecated elements
   ["contains" "attrs" {"deprecated" "true"}] 
   {:style.opacity "0.6" :style.stroke-dash "5"}])

(def directives
  {:direction "right"
   :classes {"team-platform" {:style.border "3px solid purple"}
             "team-commerce" {:style.border "3px solid green"}}})

;; Apply styling
(tmp/apply-template microservices-diagram 
  {:template microservices-template 
   :directives directives})
````

## Utility Functions

### Testing and Debugging (Clojure Library)

````clojure
(require '[dictim.tests :as t])

;; Validate test syntax
(t/valid-test? ["=" "key" "app1"])  ; => true
(t/valid-test? ["invalid" "syntax"])  ; => false

;; Test specific elements
(t/test-elem ["contains" "attrs" {"type" "api"}] 
             ["service" "API Service" {"type" "api" "version" "v1"}])  ; => true
````

### Validation (CLI)

````bash
# Validate dictim data
dict -val < data.edn

# Validate graphspec (includes template validation)
dict -g < graphspec.json  # Shows validation errors if any

# Test templates by applying them
dict -i -t template.edn < test-data.json  # Shows template errors if any
````

## Template Debugging and Best Practices

### Debugging Templates (Clojure Library)

````clojure
;; Test individual conditions
(t/test-elem ["contains" "attrs" {"type" "api"}] your-element)

;; Validate test syntax before using
(t/valid-test? your-test-condition)

;; Use simple templates first, then build complexity
(def debug-template
  [["=" "element-type" "shape"] {:style.border "1px solid red"}])  ; Mark all shapes
````

### Debugging Templates (CLI)

````bash
# Use debug mode to see intermediate D2 code
dict -iw -d -t template.edn data.edn

# Apply template and check D2 output
dict -a -t template.edn data.edn

# Start with simple templates
echo '[["=" "element-type" "shape"] {:style.border "1px solid red"}]' > debug.edn
dict -i -t debug.edn < data.json
````

### Performance Considerations

- **Order matters**: Place most specific/likely-to-match tests first
- **Minimize regex**: Use exact matches when possible, regex is slower
- **Batch attribute tests**: Group related attribute conditions together

### Common Patterns

#### Progressive Enhancement
````clojure
;; Base styling for all elements
[["=" "element-type" "shape"] {:style.fill "lightgray"}
 ;; Override for specific types
 ["contains" "attrs" {"type" "important"}] {:style.fill "red"}
 ;; Further refinement
 ["contains" "attrs" {"type" "important" "priority" "high"}] {:style.border "3px solid darkred"}]
````

#### Feature Flagging
````clojure
;; Show/hide elements based on features
[["contains" "attrs" {"feature" "beta"}] {:style.opacity "0.7" :style.stroke-dash "3"}
 ["contains" "attrs" {"feature" "deprecated"}] {:style.opacity "0.3"}]
````

#### Team/Ownership Visualization
````clojure
;; Color-code by team
[["contains" "attrs" {"team" "backend"}] {:style.fill "lightgreen"}
 ["contains" "attrs" {"team" "frontend"}] {:style.fill "lightblue"}
 ["contains" "attrs" {"team" "devops"}] {:style.fill "orange"}]
````

## Working with Multiple Templates

### Template Composition (Clojure Library)

You can apply multiple templates sequentially:

````clojure
;; Base template for structural styling
(def base-template 
  [["=" "element-type" "shape"] {:style.border "1px solid black"}])

;; Overlay template for semantic styling  
(def semantic-template
  [["contains" "attrs" {"type" "api"}] {:style.fill "lightblue"}])

;; Apply both
(-> dictim-data
    (tmp/apply-template {:template base-template})
    (tmp/apply-template {:template semantic-template :merge? true}))
````

### Template Composition (CLI)

````bash
# Apply base template first
dict -i -t base.edn < data.json | dict -a -t semantic.edn | d2 - final.svg

# Or use a master template that includes others
dict -i -t master-template.edn < data.json -o final.svg
````

### Template Inheritance

Create specialized templates from base templates:

````clojure
(def base-microservice-template
  [["contains" "attrs" {"type" "microservice"}] {:style.fill "lightblue" :style.border "1px solid blue"}])

(def production-template
  (concat base-microservice-template
          [["contains" "attrs" {"env" "production"}] {:style.border "3px solid red"}]))
````

## Removing Styles

### Clojure Library

To remove all styling attributes and return only structural data:

````clojure
(require '[dictim.template :as tmp])

;; Remove all styling
(tmp/remove-attrs styled-dictim)

;; Keep vars (since vars can contain data, not just styling)
(tmp/remove-attrs styled-dictim :retain-vars? true)
````

### CLI

````bash
# Remove styles from parsed D2
dict -p -r < styled-diagram.d2 > clean-structure.edn

# Parse and clean, output as JSON
dict -p -r -j -m < styled-diagram.d2 > clean-structure.json
````

**Note on vars**: Variables (`vars`) cross the typical dictim boundary between data (`[]`) and styling (`{}`). Since vars can be referenced in labels and other data elements, use `:retain-vars? true` when you need to preserve variable definitions during style removal.

## Summary

Templates in dictim provide a sophisticated system for conditional styling that scales from simple color changes to complex, data-driven visualizations. The new `contains`/`doesnt-contain` functionality for attributes makes it much easier to create powerful, maintainable styling rules.

Key takeaways:
- Use data-driven templates for serializable, configurable styling
- Leverage the new attribute testing for semantic styling
- Combine structural and attribute-based tests for precise control
- Apply templates incrementally for complex styling scenarios
- Debug with utility functions and simple test cases first
